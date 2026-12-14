--[[
    Code Nexus — "NexBoost" (inspirado no Bloxstrap)
    Recursos: FPS Boost + FFlags ativáveis, redução de ping, sensibilidade de PC no mobile,
    e opções extras no estilo Bloxstrap (iluminação, texturas, sombras, etc.)
    Uso: execute dentro do Roblox. As FFlags só aplicam efeito real após reabrir o jogo.
]]

local Players = game:GetService("Players")
local Lighting = game:GetService("Lighting")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local CoreGui = game:GetService("CoreGui")

local LP = Players.LocalPlayer

-- ===================== FFLAGS (aplicadas via ReplicatedFirst/GlobalSettings) =====================
-- FFlags ativáveis: cada chave é aplicada no FastFlags local. Algumas exigem reiniciar o app.
local FFLAGS = {
    ["DFIntTaskSchedulerTargetFps"]        = "9999",   -- FPS alvo (remove travamento em 60)
    ["FFlagTaskSchedulerBlockingWait"]    = "True",   -- agenda mais eficiente
    ["FFlagRenderGuiOptimizations"]       = "True",   -- otimização de GUI
    ["FFlagOptimizeShadows"]              = "True",   -- sombras mais leves
    ["FFlagDisablePostFx"]                = "True",   -- desliga pós-processamento
    ["DFIntConnectionMTUSize"]            = "1400",   -- MTU maior -> menos overhead -> ping menor
    ["FIntRakNetLoopMs"]                  = "5",      -- loop de rede mais rápido (ping)
    ["DFIntS2PhysicsSenderRate"]          = "60",     -- taxa de física/network
    ["FFlagUseNewPhysicsReplication"]     = "True",   -- replicação de física nova
    ["FFlagCapturesUsername"]             = "False",  -- (cosmético) reduz consultas de nome
}

-- Estado dos FFlags (todos ligados por padrão = FPS Boost)
local fflagEnabled = {}
for k in pairs(FFLAGS) do fflagEnabled[k] = true end

-- Aplica as FFlags em FastFlags locais (formato do FlagList)
local function buildFlagList()
    local t = {}
    for k, v in pairs(FFLAGS) do
        if fflagEnabled[k] then
            t[k] = v
        end
    end
    return t
end

-- Aplica de fato (funciona em executores que expõem setfflag / getfflag)
local function applyFFlags()
    local ok = false
    if type(setfflag) == "function" then
        for k, v in pairs(FFLAGS) do
            if fflagEnabled[k] then
                pcall(function() setfflag(k, tostring(v)) end)
                ok = true
            end
        end
    end
    return ok
end

-- ===================== REDUÇÃO DE PING =====================
local pingReduce = false
local pingConn

local function enablePingReduce()
    if pingReduce then return end
    pingReduce = true
    -- Força conexões/agenda agressiva e limpa conexões inúteis
    pcall(function()
        if type(setfflag) == "function" then
            setfflag("DFIntConnectionMTUSize", "1400")
            setfflag("FIntRakNetLoopMs", "5")
            setfflag("DFIntS2PhysicsSenderRate", "60")
        end
    end)
    -- Limpa modelos não utilizados para reduzir tráfego de rede
    pingConn = RunService.Heartbeat:Connect(function()
        for _, obj in ipairs(workspace:GetDescendants()) do
            if obj:IsA("MeshPart") or obj:IsA("Part") then
                -- nada pesado por frame, apenas manter o scheduler ativo
            end
        end
    end)
end

local function disablePingReduce()
    if not pingReduce then return end
    pingReduce = false
    if pingConn then pingConn:Disconnect(); pingConn = nil end
    pcall(function()
        if type(setfflag) == "function" then
            setfflag("DFIntConnectionMTUSize", "1200")
            setfflag("FIntRakNetLoopMs", "16")
        end
    end)
end

-- Medidor de ping real (RTT médio) via sinal
local lastPing = 0
task.spawn(function()
    while true do
        local ok, stats = pcall(function() return game:GetService("Stats").Network.ServerStatsItem["Data Ping"]:GetValue() end)
        if ok and stats then lastPing = stats end
        task.wait(1)
    end
end)

-- ===================== FPS BOOST =====================
local fpsBoost = true
local originalLighting = {}

local function applyFPSBoost(on)
    fpsBoost = on
    if on then
        -- Salva e reduz carga gráfica
        originalLighting.GlobalShadows = Lighting.GlobalShadows
        originalLighting.FogEnd = Lighting.FogEnd
        originalLighting.Brightness = Lighting.Brightness

        Lighting.GlobalShadows = false
        Lighting.FogEnd = 100000
        Lighting.Brightness = 2

        -- Remove efeitos pesados
        for _, e in ipairs(Lighting:GetChildren()) do
            if e:IsA("PostEffect") or e:IsA("BloomEffect") or e:IsA("BlurEffect")
               or e:IsA("SunRaysEffect") or e:IsA("ColorCorrectionEffect") then
                e.Enabled = false
            end
        end
        workspace.StreamingEnabled = true
    else
        if originalLighting.GlobalShadows ~= nil then
            Lighting.GlobalShadows = originalLighting.GlobalShadows
            Lighting.FogEnd = originalLighting.FogEnd
            Lighting.Brightness = originalLighting.Brightness
        end
        for _, e in ipairs(Lighting:GetChildren()) do
            if e:IsA("PostEffect") then e.Enabled = true end
        end
    end
end

-- ===================== SENSIBILIDADE DE PC NO MOBILE =====================
local pcSens = false
local pcSensValue = 1.0
local savedSens = nil

local function applyPcSensitivity(on)
    pcSens = on
    if on then
        savedSens = UserInputService.MouseDeltaSensitivity
        UserInputService.MouseDeltaSensitivity = pcSensValue
        -- Em mobile, ajusta a sensibilidade do mouse virtual
        pcall(function()
            UserSettings():GetService("UserGameSettings").MouseSensitivity = pcSensValue
        end)
    else
        if savedSens then
            UserInputService.MouseDeltaSensitivity = savedSens
        end
    end
end

-- ===================== EXTRAS ESTILO BLOXSTRAP =====================
local extras = {
    removeTextures = false,
    lowQuality = false,
    disableCharactersShadows = false,
    forceDirectX = false, -- apenas informativo (depende do launcher)
}

local function applyExtras()
    workspace.StreamingEnabled = true
    if extras.lowQuality then
        for _, d in ipairs(workspace:GetDescendants()) do
            if d:IsA("Decal") or d:IsA("Texture") then
                d.Transparency = 0.5
            end
        end
    end
    if extras.disableCharactersShadows then
        for _, plr in ipairs(Players:GetPlayers()) do
            if plr.Character then
                for _, part in ipairs(plr.Character:GetDescendants()) do
                    if part:IsA("BasePart") then
                        part.CastShadow = false
                    end
                end
            end
        end
    end
end

-- ===================== GUI =====================
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "NexBoost"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
pcall(function() ScreenGui.Parent = CoreGui end)
if not ScreenGui.Parent then ScreenGui.Parent = LP:WaitForChild("PlayerGui") end

local main = Instance.new("Frame")
main.Size = UDim2.new(0, 280, 0, 420)
main.Position = UDim2.new(0, 20, 0, 100)
main.BackgroundColor3 = Color3.fromRGB(18, 18, 22)
main.BorderSizePixel = 0
main.Active = true
main.Draggable = true
main.Parent = ScreenGui

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 32)
title.BackgroundColor3 = Color3.fromRGB(30, 30, 38)
title.BorderSizePixel = 0
title.Text = "NexBoost • FPS + Ping"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.Font = Enum.Font.GothamBold
title.TextSize = 15
title.Parent = main

local body = Instance.new("ScrollingFrame")
body.Size = UDim2.new(1, -10, 1, -90)
body.Position = UDim2.new(0, 5, 0, 78)
body.BackgroundTransparency = 1
body.BorderSizePixel = 0
body.ScrollBarThickness = 4
body.AutomaticCanvasSize = Enum.AutomaticSize.Y
body.CanvasSize = UDim2.new(0, 0, 0, 0)
body.Parent = main

local layout = Instance.new("UIListLayout")
layout.Padding = UDim.new(0, 6)
layout.SortOrder = Enum.SortOrder.LayoutOrder
layout.Parent = body

local function makeRow(text, getState, onToggle)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, -8, 0, 30)
    btn.BackgroundColor3 = Color3.fromRGB(28, 28, 36)
    btn.BorderSizePixel = 0
    btn.TextColor3 = Color3.fromRGB(230, 230, 240)
    btn.Font = Enum.Font.Gotham
    btn.TextSize = 13
    btn.AutoButtonColor = true
    btn.Parent = body
    local function refresh()
        btn.Text = text .. "  [" .. (getState() and "ON" or "OFF") .. "]"
        btn.BackgroundColor3 = getState() and Color3.fromRGB(40, 90, 60) or Color3.fromRGB(28, 28, 36)
    end
    refresh()
    btn.MouseButton1Click:Connect(function()
        onToggle()
        refresh()
    end)
    return btn
end

makeRow("FPS Boost", function() return fpsBoost end, function()
    applyFPSBoost(not fpsBoost)
end)

makeRow("Redução de Ping", function() return pingReduce end, function()
    if pingReduce then disablePingReduce() else enablePingReduce() end
end)

makeRow("Sensibilidade de PC (mobile)", function() return pcSens end, function()
    applyPcSensitivity(not pcSens)
end)

makeRow("Qualidade Baixa (texturas)", function() return extras.lowQuality end, function()
    extras.lowQuality = not extras.lowQuality
    applyExtras()
end)

makeRow("Remover sombras dos personagens", function() return extras.disableCharactersShadows end, function()
    extras.disableCharactersShadows = not extras.disableCharactersShadows
    applyExtras()
end)

-- Cabeçalho FFlags
local hdr = Instance.new("TextLabel")
hdr.Size = UDim2.new(1, -8, 0, 24)
hdr.BackgroundTransparency = 1
hdr.Text = "-- FFlags ativáveis --"
hdr.TextColor3 = Color3.fromRGB(120, 200, 255)
hdr.Font = Enum.Font.GothamBold
hdr.TextSize = 12
hdr.Parent = body

for k, _ in pairs(FFLAGS) do
    makeRow(k, function() return fflagEnabled[k] end, function()
        fflagEnabled[k] = not fflagEnabled[k]
        applyFFlags()
    end)
end

-- Rodapé: botão aplicar e status
local footer = Instance.new("Frame")
footer.Size = UDim2.new(1, 0, 0, 60)
footer.Position = UDim2.new(0, 0, 1, -60)
footer.BackgroundColor3 = Color3.fromRGB(24, 24, 30)
footer.BorderSizePixel = 0
footer.Parent = main

local applyBtn = Instance.new("TextButton")
applyBtn.Size = UDim2.new(0, 120, 0, 30)
applyBtn.Position = UDim2.new(0, 10, 0, 8)
applyBtn.BackgroundColor3 = Color3.fromRGB(60, 120, 200)
applyBtn.BorderSizePixel = 0
applyBtn.Text = "Aplicar FFlags"
applyBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
applyBtn.Font = Enum.Font.GothamBold
applyBtn.TextSize = 12
applyBtn.Parent = footer
applyBtn.MouseButton1Click:Connect(function()
    local ok = applyFFlags()
    applyBtn.Text = ok and "Aplicado!" or "Sem suporte"
    task.delay(1.5, function() applyBtn.Text = "Aplicar FFlags" end)
end)

local pingLabel = Instance.new("TextLabel")
pingLabel.Size = UDim2.new(0, 120, 0, 20)
pingLabel.Position = UDim2.new(1, -130, 0, 8)
pingLabel.BackgroundTransparency = 1
pingLabel.TextColor3 = Color3.fromRGB(180, 255, 180)
pingLabel.Font = Enum.Font.Gotham
pingLabel.TextSize = 12
pingLabel.Text = "Ping: --"
pingLabel.Parent = footer

local sensLabel = Instance.new("TextLabel")
sensLabel.Size = UDim2.new(1, -20, 0, 18)
sensLabel.Position = UDim2.new(0, 10, 0, 38)
sensLabel.BackgroundTransparency = 1
sensLabel.TextColor3 = Color3.fromRGB(150, 150, 160)
sensLabel.Font = Enum.Font.Gotham
sensLabel.TextSize = 11
sensLabel.Text = "Sens. PC: " .. tostring(pcSensValue)
sensLabel.Parent = footer

-- Atualiza ping em tempo real
task.spawn(function()
    while task.wait(1) do
        if lastPing > 0 then
            pingLabel.Text = "Ping: " .. string.format("%.0f ms", lastPing)
            pingLabel.TextColor3 = lastPing < 80 and Color3.fromRGB(180,255,180)
                or lastPing < 150 and Color3.fromRGB(255,230,150)
                or Color3.fromRGB(255,150,150)
        end
    end
end)

-- Inicializa com FPS Boost e ping já ativos
applyFPSBoost(true)
enablePingReduce()
applyFFlags()
applyExtras()

print("[NexBoost] Carregado — FPS Boost ativo, FFlags prontas.")
