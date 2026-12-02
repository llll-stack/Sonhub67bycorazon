--[[
    🐉 SON HUB FINAL BOSS — Mobile Edition
    - Tema branco
    - Otimizado pra mobile
    - Bola flutuante quando minimiza
    - ESP com status PvP (ON / IN COMBAT / OFF)
    - Auto V3 e Auto V4
    - Silent Aim = CentuDox style
    - Aba AURA: Fast Attack, M1 Fruit, M1 Fruit Void, Gun M1, Bring Mob
    - Aba PLAYERS: 7 modos de TP + slider de velocidade da órbita
    - Criado por: lucas_mdyz
    - Dragonstorm: Rajada de 20 tiros (Atualizado)
]]

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Workspace = game:GetService("Workspace")
local Stats = game:GetService("Stats")
local StarterGui = game:GetService("StarterGui")

local LocalPlayer = Players.LocalPlayer
local playerGui = LocalPlayer:WaitForChild("PlayerGui")

-- ============================================================
-- TEMA BRANCO
-- ============================================================
local T = {
    PANEL      = Color3.fromRGB(255, 255, 255),
    ELEMENT    = Color3.fromRGB(245, 245, 250),
    ELEMENT_H  = Color3.fromRGB(235, 235, 245),
    ACCENT     = Color3.fromRGB(80, 120, 255),
    ACCENT_2   = Color3.fromRGB(140, 80, 255),
    TEXT       = Color3.fromRGB(30, 30, 45),
    TEXT_DIM   = Color3.fromRGB(140, 140, 160),
    BORDER     = Color3.fromRGB(220, 220, 230),
    GREEN      = Color3.fromRGB(50, 200, 100),
    RED        = Color3.fromRGB(230, 70, 90),
    YELLOW     = Color3.fromRGB(240, 180, 60),
}

local IS_MOBILE = UserInputService.TouchEnabled and not UserInputService.KeyboardEnabled

-- ============================================================
-- CLEANUP
-- ============================================================
for _, name in ipairs({"SONHubFinalBoss", "SONHubBall", "DragonM1Button", "CompactPlayerList"}) do
    local old = playerGui:FindFirstChild(name)
    if old then old:Destroy() end
end

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "SONHubFinalBoss"
ScreenGui.ResetOnSpawn = false
ScreenGui.IgnoreGuiInset = true
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.DisplayOrder = 999
ScreenGui.Parent = playerGui

-- ============================================================
-- DRAG UNIVERSAL
-- ============================================================
local function makeDraggable(frame, handle, onClick)
    handle = handle or frame
    local dragging, dragStart, startPos, dragInput, moved
    local THRESHOLD = IS_MOBILE and 8 or 4

    local function update(input)
        local delta = input.Position - dragStart
        if not moved and delta.Magnitude > THRESHOLD then moved = true end
        frame.Position = UDim2.new(
            startPos.X.Scale, startPos.X.Offset + delta.X,
            startPos.Y.Scale, startPos.Y.Offset + delta.Y
        )
    end

    handle.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            moved = false
            dragStart = input.Position
            startPos = frame.Position
            input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then
                    dragging = false
                    if not moved and onClick then onClick() end
                end
            end)
        end
    end)

    handle.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
            dragInput = input
        end
    end)

    UserInputService.InputChanged:Connect(function(input)
        if input == dragInput and dragging then update(input) end
    end)
end

-- ============================================================
-- MAIN PANEL
-- ============================================================
local PANEL_W = IS_MOBILE and 300 or 320
local PANEL_H = IS_MOBILE and 420 or 480

local Main = Instance.new("Frame")
Main.Name = "Main"
Main.Size = UDim2.new(0, PANEL_W, 0, PANEL_H)
Main.Position = UDim2.new(0.5, -PANEL_W/2, 0.5, -PANEL_H/2)
Main.BackgroundColor3 = T.PANEL
Main.BorderSizePixel = 0
Main.ClipsDescendants = true
Main.Visible = true
Main.Parent = ScreenGui
Instance.new("UICorner", Main).CornerRadius = UDim.new(0, 14)

local MainShadow = Instance.new("ImageLabel", Main)
MainShadow.AnchorPoint = Vector2.new(0.5, 0.5)
MainShadow.Position = UDim2.new(0.5, 0, 0.5, 0)
MainShadow.Size = UDim2.new(1, 30, 1, 30)
MainShadow.BackgroundTransparency = 1
MainShadow.Image = "rbxassetid://5028857084"
MainShadow.ImageColor3 = Color3.fromRGB(0, 0, 0)
MainShadow.ImageTransparency = 0.85
MainShadow.ScaleType = Enum.ScaleType.Slice
MainShadow.SliceCenter = Rect.new(24, 24, 276, 276)
MainShadow.ZIndex = 1

local MainStroke = Instance.new("UIStroke", Main)
MainStroke.Color = T.BORDER
MainStroke.Thickness = 1.5

-- ============================================================
-- HEADER
-- ============================================================
local Header = Instance.new("Frame")
Header.Size = UDim2.new(1, 0, 0, IS_MOBILE and 46 or 44)
Header.BackgroundColor3 = T.PANEL
Header.BorderSizePixel = 0
Header.ZIndex = 2
Header.Parent = Main
Instance.new("UICorner", Header).CornerRadius = UDim.new(0, 14)

local HeaderFix = Instance.new("Frame", Header)
HeaderFix.Size = UDim2.new(1, 0, 0, 14)
HeaderFix.Position = UDim2.new(0, 0, 1, -14)
HeaderFix.BackgroundColor3 = T.PANEL
HeaderFix.BorderSizePixel = 0
HeaderFix.ZIndex = 2

local TitleAccent = Instance.new("Frame", Header)
TitleAccent.Size = UDim2.new(0, 4, 1, -18)
TitleAccent.Position = UDim2.new(0, 10, 0, 9)
TitleAccent.BackgroundColor3 = T.ACCENT
TitleAccent.BorderSizePixel = 0
TitleAccent.ZIndex = 3
Instance.new("UICorner", TitleAccent).CornerRadius = UDim.new(1, 0)

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, -100, 1, 0)
Title.Position = UDim2.new(0, 22, 0, 0)
Title.BackgroundTransparency = 1
Title.Text = "🐉 SON HUB"
Title.TextColor3 = T.TEXT
Title.Font = Enum.Font.GothamBold
Title.TextSize = IS_MOBILE and 14 or 15
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.ZIndex = 3
Title.Parent = Header

local Subtitle = Instance.new("TextLabel")
Subtitle.Size = UDim2.new(1, -100, 0, 14)
Subtitle.Position = UDim2.new(0, 22, 1, -18)
Subtitle.BackgroundTransparency = 1
Subtitle.Text = "FINAL BOSS • por lucas_mdyz"
Subtitle.TextColor3 = T.TEXT_DIM
Subtitle.Font = Enum.Font.Gotham
Subtitle.TextSize = 9
Subtitle.TextXAlignment = Enum.TextXAlignment.Left
Subtitle.ZIndex = 3
Subtitle.Parent = Header

local Minimize = Instance.new("TextButton")
Minimize.Size = UDim2.new(0, IS_MOBILE and 36 or 30, 0, IS_MOBILE and 36 or 30)
Minimize.Position = UDim2.new(1, -44, 0.5, -18)
Minimize.BackgroundColor3 = T.ELEMENT
Minimize.BorderSizePixel = 0
Minimize.Text = "−"
Minimize.TextColor3 = T.TEXT
Minimize.TextSize = IS_MOBILE and 22 or 20
Minimize.Font = Enum.Font.GothamBold
Minimize.AutoButtonColor = false
Minimize.ZIndex = 3
Minimize.Parent = Header
Instance.new("UICorner", Minimize).CornerRadius = UDim.new(0, 8)

local MinStroke = Instance.new("UIStroke", Minimize)
MinStroke.Color = T.BORDER
MinStroke.Thickness = 1

-- ============================================================
-- TAB BAR
-- ============================================================
local TabBar = Instance.new("Frame")
TabBar.Size = UDim2.new(1, -16, 0, IS_MOBILE and 36 or 32)
TabBar.Position = UDim2.new(0, 8, 0, Header.Size.Y.Offset + 6)
TabBar.BackgroundColor3 = T.ELEMENT
TabBar.BorderSizePixel = 0
TabBar.ZIndex = 2
TabBar.Parent = Main
Instance.new("UICorner", TabBar).CornerRadius = UDim.new(0, 8)

local TabLayout = Instance.new("UIListLayout", TabBar)
TabLayout.FillDirection = Enum.FillDirection.Horizontal
TabLayout.Padding = UDim.new(0, 3)
TabLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
TabLayout.VerticalAlignment = Enum.VerticalAlignment.Center

local ContentFrame = Instance.new("Frame")
ContentFrame.Size = UDim2.new(1, -16, 1, -TabBar.Position.Y.Offset - TabBar.Size.Y.Offset - 14)
ContentFrame.Position = UDim2.new(0, 8, 0, TabBar.Position.Y.Offset + TabBar.Size.Y.Offset + 6)
ContentFrame.BackgroundTransparency = 1
ContentFrame.ZIndex = 2
ContentFrame.Parent = Main

-- ============================================================
-- TABS
-- ============================================================
local Tabs = {}
local CurrentTab = nil

local function createTab(name, label, order)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0, IS_MOBILE and 52 or 58, 1, -6)
    btn.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    btn.BackgroundTransparency = 1
    btn.BorderSizePixel = 0
    btn.Text = label
    btn.TextColor3 = T.TEXT_DIM
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = IS_MOBILE and 9 or 10
    btn.AutoButtonColor = false
    btn.LayoutOrder = order
    btn.ZIndex = 3
    btn.Parent = TabBar
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)

    local container = Instance.new("ScrollingFrame")
    container.Size = UDim2.new(1, 0, 1, 0)
    container.BackgroundTransparency = 1
    container.BorderSizePixel = 0
    container.ScrollBarThickness = IS_MOBILE and 4 or 3
    container.ScrollBarImageColor3 = T.ACCENT
    container.CanvasSize = UDim2.new(0, 0, 0, 0)
    container.AutomaticCanvasSize = Enum.AutomaticSize.Y
    container.Visible = false
    container.ZIndex = 2
    container.Parent = ContentFrame

    local layout = Instance.new("UIListLayout", container)
    layout.Padding = UDim.new(0, 5)
    layout.SortOrder = Enum.SortOrder.LayoutOrder

    local pad = Instance.new("UIPadding", container)
    pad.PaddingTop = UDim.new(0, 2)
    pad.PaddingBottom = UDim.new(0, 8)

    Tabs[name] = { Button = btn, Container = container, Select = nil }

    local function select()
        for _, t in pairs(Tabs) do
            t.Container.Visible = false
            TweenService:Create(t.Button, TweenInfo.new(0.15), {BackgroundTransparency = 1}):Play()
            TweenService:Create(t.Button, TweenInfo.new(0.15), {TextColor3 = T.TEXT_DIM}):Play()
        end
        container.Visible = true
        TweenService:Create(btn, TweenInfo.new(0.15), {BackgroundTransparency = 0, BackgroundColor3 = T.ACCENT}):Play()
        TweenService:Create(btn, TweenInfo.new(0.15), {TextColor3 = Color3.fromRGB(255, 255, 255)}):Play()
        CurrentTab = name
    end

    Tabs[name].Select = select
    btn.MouseButton1Click:Connect(select)

    return container
end

local tabPlayers = createTab("players", "📋 Players", 1)
local tabAura    = createTab("aura",    "⚡ Aura",    2)
local tabCombat  = createTab("combat",  "⚔️ Combat",  3)
local tabVisual  = createTab("visual",  "👁️ Visual",  4)
local tabMisc    = createTab("misc",    "🛠️ Misc",    5)

Tabs["players"].Select()

-- ============================================================
-- ELEMENT BUILDERS
-- ============================================================
local function createOption(parent, name, order, default, onToggle)
    local rowH = IS_MOBILE and 40 or 36
    local Frame = Instance.new("Frame")
    Frame.Size = UDim2.new(1, -6, 0, rowH)
    Frame.BackgroundColor3 = T.ELEMENT
    Frame.BorderSizePixel = 0
    Frame.LayoutOrder = order
    Frame.ZIndex = 2
    Frame.Parent = parent
    Instance.new("UICorner", Frame).CornerRadius = UDim.new(0, 8)

    local Stroke = Instance.new("UIStroke", Frame)
    Stroke.Color = T.BORDER
    Stroke.Thickness = 1

    local Label = Instance.new("TextLabel")
    Label.Size = UDim2.new(1, -70, 1, 0)
    Label.Position = UDim2.new(0, 14, 0, 0)
    Label.BackgroundTransparency = 1
    Label.Text = name
    Label.TextColor3 = T.TEXT
    Label.Font = Enum.Font.Gotham
    Label.TextSize = 12
    Label.TextXAlignment = Enum.TextXAlignment.Left
    Label.TextTruncate = Enum.TextTruncate.AtEnd
    Label.ZIndex = 3
    Label.Parent = Frame

    local swW = IS_MOBILE and 46 or 42
    local swH = IS_MOBILE and 24 or 22
    local knobS = IS_MOBILE and 18 or 16

    local Switch = Instance.new("TextButton")
    Switch.Size = UDim2.new(0, swW, 0, swH)
    Switch.Position = UDim2.new(1, -swW - 10, 0.5, -swH/2)
    Switch.BackgroundColor3 = Color3.fromRGB(200, 200, 210)
    Switch.BorderSizePixel = 0
    Switch.Text = ""
    Switch.AutoButtonColor = false
    Switch.ZIndex = 3
    Switch.Parent = Frame
    Instance.new("UICorner", Switch).CornerRadius = UDim.new(1, 0)

    local sStroke = Instance.new("UIStroke", Switch)
    sStroke.Color = T.BORDER
    sStroke.Thickness = 1

    local Knob = Instance.new("Frame")
    Knob.Size = UDim2.new(0, knobS, 0, knobS)
    Knob.Position = UDim2.new(0, 3, 0.5, -knobS/2)
    Knob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    Knob.ZIndex = 4
    Knob.Parent = Switch
    Instance.new("UICorner", Knob).CornerRadius = UDim.new(1, 0)

    local state = default or false

    local function apply(s)
        state = s
        if state then
            TweenService:Create(Switch, TweenInfo.new(0.18), {BackgroundColor3 = T.ACCENT}):Play()
            TweenService:Create(Knob, TweenInfo.new(0.18), {
                Position = UDim2.new(1, -knobS - 3, 0.5, -knobS/2)
            }):Play()
        else
            TweenService:Create(Switch, TweenInfo.new(0.18), {BackgroundColor3 = Color3.fromRGB(200, 200, 210)}):Play()
            TweenService:Create(Knob, TweenInfo.new(0.18), {
                Position = UDim2.new(0, 3, 0.5, -knobS/2)
            }):Play()
        end
        if onToggle then onToggle(state) end
    end

    Switch.MouseButton1Click:Connect(function() apply(not state) end)

    if default then task.defer(function() apply(true) end) end

    return { Frame = Frame, Apply = apply, Get = function() return state end }
end

local function createButton(parent, name, order, callback)
    local rowH = IS_MOBILE and 40 or 36
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, -6, 0, rowH)
    btn.BackgroundColor3 = T.ELEMENT
    btn.BorderSizePixel = 0
    btn.Text = name
    btn.TextColor3 = T.TEXT
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 12
    btn.AutoButtonColor = false
    btn.LayoutOrder = order
    btn.ZIndex = 2
    btn.Parent = parent
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 8)

    local Stroke = Instance.new("UIStroke", btn)
    Stroke.Color = T.BORDER
    Stroke.Thickness = 1

    btn.MouseEnter:Connect(function()
        TweenService:Create(btn, TweenInfo.new(0.15), {BackgroundColor3 = T.ELEMENT_H}):Play()
        TweenService:Create(Stroke, TweenInfo.new(0.15), {Color = T.ACCENT}):Play()
    end)
    btn.MouseLeave:Connect(function()
        TweenService:Create(btn, TweenInfo.new(0.15), {BackgroundColor3 = T.ELEMENT}):Play()
        TweenService:Create(Stroke, TweenInfo.new(0.15), {Color = T.BORDER}):Play()
    end)
    btn.MouseButton1Click:Connect(function()
        if callback then callback() end
    end)
    return btn
end

local function createLabel(parent, text, order)
    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1, -6, 0, 24)
    lbl.BackgroundTransparency = 1
    lbl.Text = text
    lbl.TextColor3 = T.TEXT_DIM
    lbl.Font = Enum.Font.Gotham
    lbl.TextSize = 10
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.LayoutOrder = order
    lbl.ZIndex = 2
    lbl.Parent = parent
    return lbl
end

-- ============================================================
-- HELPERS
-- ============================================================
local function getHRP(char) return char and char:FindFirstChild("HumanoidRootPart") end
local function getHum(char) return char and char:FindFirstChildOfClass("Humanoid") end

local function isInSafeZone(plr)
    local root = getHRP(plr.Character)
    if not root then return true end
    local pos = root.Position
    if (pos - Vector3.new(-2010.7, 7.2, -2800.5)).Magnitude < 160 then return true end
    if (pos - Vector3.new(-1160, 8, 3400)).Magnitude < 200 then return true end
    if (pos - Vector3.new(920, 15, 3800)).Magnitude < 180 then return true end
    if (pos - Vector3.new(2280, 15, 905)).Magnitude < 150 then return true end
    return false
end

local function isTargetProtected(targetPlayer)
    if not targetPlayer then return true end
    local char = targetPlayer.Character
    if not char then return true end
    if char:GetAttribute("SafeZone") == true or char:GetAttribute("PvpDisabled") == true
        or char:GetAttribute("CombatProtected") == true or char:GetAttribute("PVP") == false then return true end
    if char:FindFirstChildWhichIsA("ForceField") then return true end
    return false
end

local function getClosestAny(range)
    local myRoot = getHRP(LocalPlayer.Character)
    if not myRoot then return nil end
    local closest, best = nil, range or 170
    for _, plr in pairs(Players:GetPlayers()) do
        if plr ~= LocalPlayer and plr.Character then
            local hum = getHum(plr.Character)
            local root = getHRP(plr.Character)
            if hum and hum.Health > 0 and root then
                local d = (root.Position - myRoot.Position).Magnitude
                if d < best then best = d; closest = {Root = root, Model = plr.Character} end
            end
        end
    end
    local enemies = Workspace:FindFirstChild("Enemies")
    if enemies then
        for _, npc in pairs(enemies:GetChildren()) do
            if npc:IsA("Model") then
                local hum = getHum(npc)
                local root = getHRP(npc)
                if hum and hum.Health > 0 and root then
                    local d = (root.Position - myRoot.Position).Magnitude
                    if d < best then best = d; closest = {Root = root, Model = npc} end
                end
            end
        end
    end
    return closest
end

-- ============================================================
-- STATE
-- ============================================================
local S = {
    DragonM1 = false, DragonAttackMobs = true, DragonAttackPlayers = true,
    FastAttack = false, Hitbox = false, Aimbot = false, TPNearest = false,
    ESP = false, FOV = false, NoClip = false, FlyV5 = false,
    AutoV3 = false, AutoV4 = false,
    FruitM1 = false, VoidFruitM1 = false, BringMob = false,
}

-- ============================================================
-- TAB PLAYERS
-- ============================================================
local Following = {}
local PlayerRows = {}

local FollowMode = "side"
local orbitAngle = 0
local OrbitSpeed = 3

local function GetRoots(targetPlayer)
    local tc = targetPlayer.Character
    local mc = LocalPlayer.Character
    if not tc or not mc then return nil, nil end
    local tr = tc:FindFirstChild("HumanoidRootPart")
    local mr = mc:FindFirstChild("HumanoidRootPart")
    if not tr or not mr then return nil, nil end
    return tr, mr
end

local function getFollowCFrame(targetRoot)
    local off
    if FollowMode == "side" then
        off = CFrame.new(5, 0, 0)
    elseif FollowMode == "below" then
        off = CFrame.new(0, -5, 0)
    elseif FollowMode == "above" then
        off = CFrame.new(0, 5, 0)
    elseif FollowMode == "inside" then
        off = CFrame.new(0, 0, 0)
    elseif FollowMode == "front" then
        off = CFrame.new(0, 0, -5)
    elseif FollowMode == "behind" then
        off = CFrame.new(0, 0, 5)
    elseif FollowMode == "orbit" then
        local r = 6
        local ox = math.cos(orbitAngle) * r
        local oz = math.sin(orbitAngle) * r
        return targetRoot.CFrame * CFrame.new(ox, 0, oz)
    end
    return targetRoot.CFrame * off
end

-- ============================================================
-- SELETOR DE MODO + SLIDER DE VELOCIDADE
-- ============================================================
local modeFrame = Instance.new("Frame")
modeFrame.Name = "__ModeSelector"
modeFrame.Size = UDim2.new(1, -6, 0, 122)
modeFrame.BackgroundColor3 = T.ELEMENT
modeFrame.BorderSizePixel = 0
modeFrame.LayoutOrder = 0
modeFrame.ZIndex = 2
modeFrame.Parent = tabPlayers
Instance.new("UICorner", modeFrame).CornerRadius = UDim.new(0, 8)
local modeStroke = Instance.new("UIStroke", modeFrame)
modeStroke.Color = T.ACCENT
modeStroke.Thickness = 1

local modeLabel = Instance.new("TextLabel")
modeLabel.Size = UDim2.new(1, -20, 0, 18)
modeLabel.Position = UDim2.new(0, 10, 0, 4)
modeLabel.BackgroundTransparency = 1
modeLabel.Text = "🎯 Modo do TP: Lado"
modeLabel.TextColor3 = T.TEXT
modeLabel.Font = Enum.Font.GothamBold
modeLabel.TextSize = 11
modeLabel.TextXAlignment = Enum.TextXAlignment.Left
modeLabel.ZIndex = 3
modeLabel.Parent = modeFrame

local MODES = {
    {key = "side",   label = "Lado",    row = 1, col = 1, total = 4},
    {key = "below",  label = "Embaixo", row = 1, col = 2, total = 4},
    {key = "above",  label = "Em cima", row = 1, col = 3, total = 4},
    {key = "inside", label = "Dentro",  row = 1, col = 4, total = 4},
    {key = "front",  label = "Frente",  row = 2, col = 1, total = 3},
    {key = "behind", label = "Atrás",   row = 2, col = 2, total = 3},
    {key = "orbit",  label = "Orbit",   row = 2, col = 3, total = 3},
}

local modeUpdaters = {}

for _, m in ipairs(MODES) do
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1/m.total, -6, 0, 22)
    btn.Position = UDim2.new((m.col - 1) / m.total, 4, 0, (m.row == 1) and 24 or 48)
    btn.BackgroundColor3 = T.ELEMENT_H
    btn.BorderSizePixel = 0
    btn.Text = m.label
    btn.TextColor3 = T.TEXT
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 9
    btn.AutoButtonColor = false
    btn.ZIndex = 3
    btn.Parent = modeFrame
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 5)
    local btnStroke = Instance.new("UIStroke", btn)
    btnStroke.Color = T.BORDER
    btnStroke.Thickness = 1

    local function update()
        if FollowMode == m.key then
            btn.BackgroundColor3 = T.ACCENT
            btn.TextColor3 = Color3.fromRGB(255, 255, 255)
            btnStroke.Color = T.ACCENT
        else
            btn.BackgroundColor3 = T.ELEMENT_H
            btn.TextColor3 = T.TEXT
            btnStroke.Color = T.BORDER
        end
    end
    modeUpdaters[#modeUpdaters + 1] = update

    btn.MouseButton1Click:Connect(function()
        FollowMode = m.key
        orbitAngle = 0
        modeLabel.Text = "🎯 Modo do TP: " .. m.label
        for _, u in ipairs(modeUpdaters) do u() end
    end)

    update()
end

local speedLabel = Instance.new("TextLabel")
speedLabel.Size = UDim2.new(1, -20, 0, 14)
speedLabel.Position = UDim2.new(0, 10, 0, 74)
speedLabel.BackgroundTransparency = 1
speedLabel.Text = string.format("🔄 Velocidade da órbita: %.1f", OrbitSpeed)
speedLabel.TextColor3 = T.TEXT
speedLabel.Font = Enum.Font.GothamBold
speedLabel.TextSize = 10
speedLabel.TextXAlignment = Enum.TextXAlignment.Left
speedLabel.ZIndex = 3
speedLabel.Parent = modeFrame

local speedTrack = Instance.new("Frame")
speedTrack.Size = UDim2.new(1, -20, 0, 6)
speedTrack.Position = UDim2.new(0, 10, 0, 94)
speedTrack.BackgroundColor3 = Color3.fromRGB(220, 220, 225)
speedTrack.BorderSizePixel = 0
speedTrack.ZIndex = 3
speedTrack.Parent = modeFrame
Instance.new("UICorner", speedTrack).CornerRadius = UDim.new(0, 3)

local speedFill = Instance.new("Frame")
speedFill.Size = UDim2.new(0, 0, 1, 0)
speedFill.BackgroundColor3 = T.ACCENT
speedFill.BorderSizePixel = 0
speedFill.ZIndex = 4
speedFill.Parent = speedTrack
Instance.new("UICorner", speedFill).CornerRadius = UDim.new(0, 3)

local speedKnob = Instance.new("Frame")
speedKnob.Size = UDim2.new(0, 12, 0, 12)
speedKnob.AnchorPoint = Vector2.new(0.5, 0.5)
speedKnob.Position = UDim2.new(0, 0, 0.5, 0)
speedKnob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
speedKnob.ZIndex = 5
speedKnob.Parent = speedTrack
Instance.new("UICorner", speedKnob).CornerRadius = UDim.new(1, 0)
local speedKnobStroke = Instance.new("UIStroke", speedKnob)
speedKnobStroke.Color = T.ACCENT
speedKnobStroke.Thickness = 2

local speedHit = Instance.new("TextButton")
speedHit.Size = UDim2.new(1, 0, 0, 24)
speedHit.Position = UDim2.new(0, 0, 0, 86)
speedHit.BackgroundTransparency = 1
speedHit.Text = ""
speedHit.ZIndex = 6
speedHit.Parent = modeFrame

local SPEED_MIN, SPEED_MAX = 0.5, 10

local function setOrbitSpeed(v)
    OrbitSpeed = math.clamp(v, SPEED_MIN, SPEED_MAX)
    local a = (OrbitSpeed - SPEED_MIN) / (SPEED_MAX - SPEED_MIN)
    speedFill.Size = UDim2.new(a, 0, 1, 0)
    speedKnob.Position = UDim2.new(a, 0, 0.5, 0)
    speedLabel.Text = string.format("🔄 Velocidade da órbita: %.1f", OrbitSpeed)
end

setOrbitSpeed(OrbitSpeed)

local draggingSpeed = false
local function setOrbitFromX(x)
    local a = math.clamp((x - speedTrack.AbsolutePosition.X) / math.max(speedTrack.AbsoluteSize.X, 1), 0, 1)
    local v = SPEED_MIN + (SPEED_MAX - SPEED_MIN) * a
    setOrbitSpeed(v)
end

speedHit.InputBegan:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1
        or i.UserInputType == Enum.UserInputType.Touch then
        draggingSpeed = true
        setOrbitFromX(i.Position.X)
        i.Changed:Connect(function()
            if i.UserInputState == Enum.UserInputState.End then draggingSpeed = false end
        end)
    end
end)

UserInputService.InputChanged:Connect(function(i)
    if draggingSpeed and (i.UserInputType == Enum.UserInputType.MouseMovement
        or i.UserInputType == Enum.UserInputType.Touch) then
        setOrbitFromX(i.Position.X)
    end
end)

-- ============================================================
-- LINHA DE PLAYER
-- ============================================================
local function CreatePlayerRow(player, order)
    local Box = Instance.new("Frame")
    Box.Name = player.Name
    Box.Size = UDim2.new(1, -6, 0, IS_MOBILE and 52 or 48)
    Box.BackgroundColor3 = T.ELEMENT
    Box.BorderSizePixel = 0
    Box.LayoutOrder = order
    Box.ZIndex = 2
    Box.Parent = tabPlayers
    Instance.new("UICorner", Box).CornerRadius = UDim.new(0, 8)

    local BoxStroke = Instance.new("UIStroke", Box)
    BoxStroke.Color = T.BORDER
    BoxStroke.Thickness = 1

    local Avatar = Instance.new("ImageLabel")
    Avatar.Size = UDim2.new(0, IS_MOBILE and 34 or 31, 0, IS_MOBILE and 34 or 31)
    Avatar.Position = UDim2.new(0, 8, 0.5, -(IS_MOBILE and 17 or 15))
    Avatar.BackgroundColor3 = T.ELEMENT_H
    Avatar.BorderSizePixel = 0
    Avatar.ZIndex = 3
    Avatar.Parent = Box
    Instance.new("UICorner", Avatar).CornerRadius = UDim.new(0, 6)

    local AvatarStroke = Instance.new("UIStroke", Avatar)
    AvatarStroke.Color = T.BORDER
    AvatarStroke.Thickness = 1

    task.spawn(function()
        local ok, img = pcall(function()
            return Players:GetUserThumbnailAsync(player.UserId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size100x100)
        end)
        if ok and Avatar.Parent then Avatar.Image = img end
    end)

    local Name = Instance.new("TextLabel")
    Name.Size = UDim2.new(1, -135, 0, 14)
    Name.Position = UDim2.new(0, IS_MOBILE and 50 or 45, 0, 3)
    Name.BackgroundTransparency = 1
    Name.Text = player.DisplayName
    Name.TextColor3 = T.TEXT
    Name.TextSize = 12
    Name.Font = Enum.Font.GothamMedium
    Name.TextXAlignment = Enum.TextXAlignment.Left
    Name.TextTruncate = Enum.TextTruncate.AtEnd
    Name.ZIndex = 3
    Name.Parent = Box

    local HPBg = Instance.new("Frame")
    HPBg.Size = UDim2.new(0, 90, 0, 5)
    HPBg.Position = UDim2.new(0, IS_MOBILE and 50 or 45, 0, 20)
    HPBg.BackgroundColor3 = Color3.fromRGB(220, 220, 225)
    HPBg.BorderSizePixel = 0
    HPBg.ZIndex = 3
    HPBg.Parent = Box
    Instance.new("UICorner", HPBg).CornerRadius = UDim.new(0, 3)

    local HPFill = Instance.new("Frame")
    HPFill.Size = UDim2.new(1, 0, 1, 0)
    HPFill.BackgroundColor3 = T.GREEN
    HPFill.BorderSizePixel = 0
    HPFill.ZIndex = 4
    HPFill.Parent = HPBg
    Instance.new("UICorner", HPFill).CornerRadius = UDim.new(0, 3)

    local PvPText = Instance.new("TextLabel")
    PvPText.Size = UDim2.new(0, 110, 0, 12)
    PvPText.Position = UDim2.new(0, IS_MOBILE and 50 or 45, 0, 27)
    PvPText.BackgroundTransparency = 1
    PvPText.Text = "PvP ON"
    PvPText.TextColor3 = T.GREEN
    PvPText.Font = Enum.Font.GothamBold
    PvPText.TextSize = 10
    PvPText.TextXAlignment = Enum.TextXAlignment.Left
    PvPText.ZIndex = 3
    PvPText.Parent = Box

    local TP = Instance.new("TextButton")
    TP.Size = UDim2.new(0, IS_MOBILE and 46 or 42, 0, IS_MOBILE and 28 or 26)
    TP.Position = UDim2.new(1, -50, 0.5, -(IS_MOBILE and 14 or 13))
    TP.BackgroundColor3 = T.RED
    TP.BorderSizePixel = 0
    TP.Text = "TP"
    TP.TextColor3 = Color3.fromRGB(255, 255, 255)
    TP.TextSize = 11
    TP.Font = Enum.Font.GothamBold
    TP.AutoButtonColor = false
    TP.ZIndex = 3
    TP.Parent = Box
    Instance.new("UICorner", TP).CornerRadius = UDim.new(0, 6)

    local TPStroke = Instance.new("UIStroke", TP)
    TPStroke.Color = T.RED
    TPStroke.Thickness = 1

    Following[player] = false

    local function updateRow()
        if Following[player] then
            TweenService:Create(TP, TweenInfo.new(0.2), {BackgroundColor3 = T.GREEN}):Play()
            TweenService:Create(TPStroke, TweenInfo.new(0.2), {Color = T.GREEN}):Play()
            TweenService:Create(BoxStroke, TweenInfo.new(0.2), {Color = T.GREEN}):Play()
        else
            TweenService:Create(TP, TweenInfo.new(0.2), {BackgroundColor3 = T.RED}):Play()
            TweenService:Create(TPStroke, TweenInfo.new(0.2), {Color = T.RED}):Play()
            TweenService:Create(BoxStroke, TweenInfo.new(0.2), {Color = T.BORDER}):Play()
        end
    end

    TP.MouseButton1Click:Connect(function()
        local newState = not Following[player]
        local targetRoot, myRoot = GetRoots(player)

        if newState and targetRoot and myRoot then
            Following[player] = true
            myRoot.CFrame = getFollowCFrame(targetRoot)
            updateRow()
        else
            Following[player] = false
            updateRow()
        end
    end)

    PlayerRows[player] = {
        Box = Box, TP = TP, Update = updateRow,
        HPFill = HPFill, PvPText = PvPText,
    }
    updateRow()
end

local function RefreshPlayers()
    for _, child in ipairs(tabPlayers:GetChildren()) do
        if child:IsA("Frame") and child.Name ~= "__ModeSelector" then
            child:Destroy()
        end
    end
    PlayerRows = {}

    local list = {}
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= LocalPlayer then table.insert(list, p) end
    end
    table.sort(list, function(a, b)
        return (a.DisplayName or a.Name) < (b.DisplayName or b.Name)
    end)

    for i, p in ipairs(list) do CreatePlayerRow(p, i) end
end

-- ============================================================
-- LOOP DE FOLLOW
-- ============================================================
RunService.Heartbeat:Connect(function(dt)
    if not dt or dt <= 0 then dt = 1/60 end
    for player, enabled in pairs(Following) do
        if enabled and player and player.Parent then
            local targetRoot, myRoot = GetRoots(player)
            if targetRoot and myRoot then
                if FollowMode == "orbit" then
                    orbitAngle = (orbitAngle + dt * OrbitSpeed) % (2 * math.pi)
                end
                myRoot.CFrame = getFollowCFrame(targetRoot)
            end
        end
    end
end)

-- ============================================================
-- UPDATE HP BAR + PVP STATUS
-- ============================================================
RunService.RenderStepped:Connect(function()
    for player, data in pairs(PlayerRows) do
        if player and player.Parent and data.Box and data.Box.Parent then
            local char = player.Character
            local hum = char and char:FindFirstChildOfClass("Humanoid")
            if hum then
                local hpPct = math.clamp(hum.Health / math.max(hum.MaxHealth, 1), 0, 1)
                data.HPFill.Size = UDim2.new(hpPct, 0, 1, 0)
                if hpPct <= 0.25 then
                    data.HPFill.BackgroundColor3 = T.RED
                elseif hpPct <= 0.6 then
                    data.HPFill.BackgroundColor3 = T.YELLOW
                else
                    data.HPFill.BackgroundColor3 = T.GREEN
                end

                if isTargetProtected(player) then
                    data.PvPText.Text = "PvP OFF"
                    data.PvPText.TextColor3 = T.RED
                else
                    local inCombat = false
                    local ic = char:GetAttribute("InCombat")
                    if ic == true or ic == 1 or ic == "1" then inCombat = true end
                    local icP = player:GetAttribute("InCombat")
                    if icP == true or icP == 1 or icP == "1" then inCombat = true end
                    if inCombat then
                        data.PvPText.Text = "IN COMBAT"
                        data.PvPText.TextColor3 = T.YELLOW
                    else
                        data.PvPText.Text = "PvP ON"
                        data.PvPText.TextColor3 = T.GREEN
                    end
                end
            else
                data.HPFill.Size = UDim2.new(0, 0, 1, 0)
                data.PvPText.Text = "—"
                data.PvPText.TextColor3 = T.TEXT_DIM
            end
        end
    end
end)

Players.PlayerAdded:Connect(function()
    task.wait(0.2); RefreshPlayers()
end)
Players.PlayerRemoving:Connect(function(p)
    Following[p] = nil
    task.wait(0.1); RefreshPlayers()
end)

RefreshPlayers()

-- ============================================================
-- GUN M1 (DRAGONSTORM ATUALIZADO - 20 TIROS POR RAJADA)
-- ============================================================
_G.G_DragonGunM1 = false
_G.G_AttackMobs = true
_G.G_AttackPlayers = true

local Dragon = (function()
    local Modules = ReplicatedStorage:WaitForChild("Modules", 10)
    if not Modules then return nil end
    local DragonNet = Modules:WaitForChild("Net", 10)
    if not DragonNet then return nil end
    local ShootGunEvent = DragonNet:WaitForChild("RE/ShootGunEvent", 10)
    local Remotes = ReplicatedStorage:WaitForChild("Remotes", 10)
    if not Remotes then return nil end
    local Validator2 = Remotes:WaitForChild("Validator2", 10)
    if not ShootGunEvent or not Validator2 then return nil end

    local getupval = debug.getupvalue or getupvalue
    local setupval = debug.setupvalue or setupvalue
    local getupvals = debug.getupvalues or getupvalues

    local ShootFunction
    local V_Idx = { v26 = 12, v22 = 13, v25 = 14, v21 = 15, v23 = 16, v24 = 17, v27 = 18 }

    -- CONFIGURAÇÃO DO NOVO DRAGONSTORM
    local FIRE_INTERVAL = 0.085  -- Tempo entre as rajadas
    local SHOTS_PER_TICK = 20    -- 20 tiros de uma vez

    local function InitDragonGun()
        local success, result = pcall(require, ReplicatedStorage:WaitForChild("Controllers"):WaitForChild("CombatController"))
        if success and type(result) == "table" and result.Attack then
            ShootFunction = getupval(result.Attack, 9)
        end
    end

    local function GetNextValidator()
        if not ShootFunction then InitDragonGun() end
        if not ShootFunction then return 0, 0 end
        local upvals = getupvals(ShootFunction)
        if not upvals then return 0, 0 end
        if upvals[V_Idx.v21] ~= 727595 then
            for i, v in pairs(upvals) do
                if v == 727595 then
                    local offset = i - 15
                    V_Idx.v21 = i; V_Idx.v22 = 13 + offset; V_Idx.v23 = 16 + offset
                    V_Idx.v24 = 17 + offset; V_Idx.v26 = 12 + offset; V_Idx.v25 = 14 + offset
                    V_Idx.v27 = 18 + offset
                    break
                end
            end
        end
        local v1 = getupval(ShootFunction, V_Idx.v21)
        local v2 = getupval(ShootFunction, V_Idx.v22)
        local v3 = getupval(ShootFunction, V_Idx.v23)
        local v4 = getupval(ShootFunction, V_Idx.v24)
        local v5 = getupval(ShootFunction, V_Idx.v25)
        local v6 = getupval(ShootFunction, V_Idx.v26)
        local v7 = getupval(ShootFunction, V_Idx.v27)
        if not (v1 and v2 and v3 and v4 and v5 and v6 and v7) then return 0, 0 end
        local v8 = v6 * v2
        local v9 = (v5 * v2 + v6 * v1) % v3
        v9 = (v9 * v3 + v8) % v4
        v5 = math.floor(v9 / v3)
        v6 = v9 - v5 * v3
        v7 = v7 + 1
        setupval(ShootFunction, V_Idx.v25, v5)
        setupval(ShootFunction, V_Idx.v26, v6)
        setupval(ShootFunction, V_Idx.v27, v7)
        return math.floor(v9 / v4 * 16777215), v7
    end

    local function GetClosestTarget()
        local char = LocalPlayer.Character
        local root = char and char:FindFirstChild("HumanoidRootPart")
        if not root then return nil end
        local closest, dist = nil, math.huge
        local myPos = root.Position

        if _G.G_AttackMobs then
            local enemies = workspace:FindFirstChild("Enemies")
            if enemies then
                for _, enemy in enemies:GetChildren() do
                    local hum = enemy:FindFirstChildOfClass("Humanoid")
                    local r = enemy:FindFirstChild("HumanoidRootPart")
                    if hum and hum.Health > 0 and r then
                        local d = (r.Position - myPos).Magnitude
                        if d < dist then dist = d; closest = r end
                    end
                end
            end
            -- ATUALIZADO: Pega todos os SeaBeasts de uma vez
            local seaBeasts = workspace:FindFirstChild("SeaBeasts")
            if seaBeasts then
                for _, beast in ipairs(seaBeasts:GetChildren()) do
                    local part = beast:IsA("BasePart") and beast
                        or beast.PrimaryPart
                        or beast:FindFirstChildWhichIsA("BasePart", true)
                    if part then
                        local d = (part.Position - myPos).Magnitude
                        if d < dist then dist = d; closest = part end
                    end
                end
            end
        end

        if _G.G_AttackPlayers then
            for _, player in pairs(Players:GetPlayers()) do
                if player ~= LocalPlayer and player.Character then
                    local hum = player.Character:FindFirstChildOfClass("Humanoid")
                    local r = player.Character:FindFirstChild("HumanoidRootPart")
                    if hum and hum.Health > 0 and r then
                        local d = (r.Position - myPos).Magnitude
                        if d < dist then dist = d; closest = r end
                    end
                end
            end
        end
        return closest
    end

    -- LOOP PRINCIPAL (NOVA RAJADA DE 20 TIROS)
    task.spawn(function()
        while true do
            task.wait(FIRE_INTERVAL)
            if not _G.G_DragonGunM1 then continue end
            pcall(function()
                local char = LocalPlayer.Character
                local tool = char and char:FindFirstChildOfClass("Tool")
                if not tool or tool.ToolTip ~= "Gun" then return end
                local target = GetClosestTarget()
                if not target then return end

                -- Dá a rajada de 20 tiros
                for _ = 1, SHOTS_PER_TICK do
                    local code, count = GetNextValidator()
                    if code ~= 0 then Validator2:FireServer(code, count) end
                    tool:SetAttribute("LocalOverheat", 0)
                    tool:SetAttribute("LocalTotalShots", (tool:GetAttribute("LocalTotalShots") or 0) + 1)
                    ShootGunEvent:FireServer(target.Position, { target })
                end
            end)
        end
    end)

    return true
end)()

-- ============================================================
-- FAST ATTACK
-- ============================================================
task.spawn(function()
    while true do
        if S.FastAttack then
            local tool = LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Tool")
            if tool then
                local Modules = ReplicatedStorage:FindFirstChild("Modules")
                local Net = Modules and Modules:FindFirstChild("Net")
                local RA = Net and Net:FindFirstChild("RE/RegisterAttack")
                local RH = Net and Net:FindFirstChild("RE/RegisterHit")
                local target = getClosestAny(170)
                if RA and RH and target then
                    local model = target.Model
                    local head = model:FindFirstChild("Head") or target.Root
                    pcall(function()
                        RA:FireServer(0.01)
                        local hits = {}
                        for _, p in pairs(model:GetDescendants()) do
                            if p:IsA("BasePart") then table.insert(hits, {model, p}) end
                        end
                        if #hits == 0 then table.insert(hits, {model, target.Root}) end
                        RH:FireServer(head, hits)
                    end)
                end
            end
            task.wait(0.025)
        else
            task.wait(0.1)
        end
    end
end)

-- ============================================================
-- AURA: M1 FRUIT
-- ============================================================
local function getFruit()
    local char = LocalPlayer.Character
    if char then
        for _, t in ipairs(char:GetChildren()) do
            if t:IsA("Tool") and t.ToolTip == "Blox Fruit" then return t end
        end
    end
    local bp = LocalPlayer:FindFirstChild("Backpack")
    if bp then
        for _, t in ipairs(bp:GetChildren()) do
            if t:IsA("Tool") and t.ToolTip == "Blox Fruit" then return t end
        end
    end
    return nil
end

local FRUIT_RANGE = 500
local function fruitM1Tick()
    local fruit = getFruit()
    local remote = fruit and fruit:FindFirstChild("LeftClickRemote")
    local myHRP = getHRP(LocalPlayer.Character)
    if not remote or not myHRP then return end

    local function hit(model)
        local hrp, hum = getHRP(model), getHum(model)
        if hrp and hum and hum.Health > 0 and (hrp.Position - myHRP.Position).Magnitude < FRUIT_RANGE then
            local dir = (hrp.Position - myHRP.Position).Unit
            pcall(function() remote:FireServer(dir, 1, true) end)
        end
    end

    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= LocalPlayer and p.Character then hit(p.Character) end
    end
    local enemies = Workspace:FindFirstChild("Enemies")
    if enemies then
        for _, npc in ipairs(enemies:GetChildren()) do hit(npc) end
    end
end

task.spawn(function()
    while true do
        if S.FruitM1 then pcall(fruitM1Tick) end
        task.wait(0.1)
    end
end)

-- ============================================================
-- AURA: M1 FRUIT VOID
-- ============================================================
local VOID_VEC = Vector3.new(9e30, 9e30, 9e30)
local function getMaxCombo(tool)
    if not tool then return 5 end
    local n = tool.Name
    if n == "T-Rex-T-Rex" then return 4 end
    if n == "Blade-Blade" then return 2 end
    if n == "Pain-Pain" then return 4 end
    if n == "Control-Control" then return 4 end
    if n == "Gas-Gas" then return 5 end
    if n == "Dragon-Dragon" then
        local char = LocalPlayer.Character
        return (char and char:FindFirstChild("DragonHybrid")) and 5 or 3
    end
    return 5
end

task.spawn(function()
    while true do
        if S.VoidFruitM1 then
            pcall(function()
                local fruit = getFruit()
                local remote = fruit and fruit:FindFirstChild("LeftClickRemote")
                if remote then remote:FireServer(VOID_VEC, getMaxCombo(fruit), true) end
            end)
        end
        task.wait(0.3)
    end
end)

-- ============================================================
-- AURA: BRING MOB
-- ============================================================
local BRING = {
    range      = 500,
    feetOffset = 17,
    ownerCheck = 300,
}

local Bring = { conn = nil, cache = {} }

local function bringParts(enemy)
    local c = Bring.cache[enemy]
    if c and c.hum.Parent and c.root.Parent then return c end
    local hum = enemy:FindFirstChildOfClass("Humanoid")
    local root = enemy:FindFirstChild("HumanoidRootPart")
    if not hum or not root then
        Bring.cache[enemy] = nil
        return nil
    end
    c = {
        hum = hum, root = root, cleared = false,
        orig = {ws = hum.WalkSpeed, jp = hum.JumpPower, jh = hum.JumpHeight, ujp = hum.UseJumpPower},
    }
    Bring.cache[enemy] = c
    return c
end

local function bringIsOwner(root)
    local chars = Workspace:FindFirstChild("Characters")
    if not chars then return true end
    for _, other in ipairs(chars:GetChildren()) do
        if other.Name ~= LocalPlayer.Name then
            local oRoot = other:FindFirstChild("HumanoidRootPart")
            if oRoot and (oRoot.Position - root.Position).Magnitude <= BRING.ownerCheck then
                return false
            end
        end
    end
    return true
end

local function stopBring()
    if Bring.conn then Bring.conn:Disconnect(); Bring.conn = nil end
    for _, c in pairs(Bring.cache) do
        if c.hum.Parent then
            pcall(function()
                c.hum.UseJumpPower = c.orig.ujp
                c.hum.WalkSpeed = c.orig.ws
                c.hum.JumpPower = c.orig.jp
                c.hum.JumpHeight = c.orig.jh
            end)
        end
    end
    Bring.cache = {}
end

local function startBring()
    if Bring.conn then return end
    Bring.conn = RunService.Heartbeat:Connect(function()
        pcall(function()
            local char = LocalPlayer.Character
            local hrp, hum = getHRP(char), getHum(char)
            if not hrp or not hum or hum.Health <= 0 then return end

            if sethiddenproperty then
                sethiddenproperty(LocalPlayer, "SimulationRadius", math.huge)
            end

            local feet = hrp.Position - Vector3.new(0, BRING.feetOffset, 0)
            local enemies = Workspace:FindFirstChild("Enemies")
            if not enemies then return end

            for _, enemy in ipairs(enemies:GetChildren()) do
                if enemy:IsA("Model") then
                    local c = bringParts(enemy)
                    if c and c.hum.Health > 0 then
                        local d = (c.root.Position - feet).Magnitude
                        if d <= BRING.range then
                            if not c.cleared then
                                for _, part in ipairs(enemy:GetDescendants()) do
                                    if part:IsA("BasePart") and part.CanCollide then
                                        part.CanCollide = false
                                    end
                                end
                                c.cleared = true
                            end
                            c.hum.UseJumpPower = true
                            c.hum.WalkSpeed = 0
                            c.hum.JumpPower = 0
                            c.hum.JumpHeight = 0
                            if d > 0.5 and bringIsOwner(c.root) then
                                c.root.CFrame = CFrame.new(feet)
                            end
                        end
                    end
                end
            end
        end)
    end)
end

-- ============================================================
-- AUTO V3 / V4
-- ============================================================
task.spawn(function()
    while true do
        if S.AutoV4 then
            pcall(function()
                local char = LocalPlayer.Character
                if not char then return end
                local bp = LocalPlayer:FindFirstChild("Backpack")
                local awk = (bp and bp:FindFirstChild("Awakening")) or char:FindFirstChild("Awakening")
                if awk and awk:FindFirstChild("RemoteFunction") then
                    awk.RemoteFunction:InvokeServer(true)
                end
                local remotes = ReplicatedStorage:FindFirstChild("Remotes")
                if remotes and remotes:FindFirstChild("CommF_") then
                    pcall(function() remotes.CommF_:InvokeServer("ActivateV4") end)
                    pcall(function() remotes.CommF_:InvokeServer("Awakener", "Start") end)
                end
            end)
        end
        if S.AutoV3 then
            pcall(function()
                local remotes = ReplicatedStorage:FindFirstChild("Remotes")
                if remotes and remotes:FindFirstChild("CommE") then
                    remotes.CommE:FireServer("ActivateAbility")
                end
            end)
        end
        task.wait(0.65)
    end
end)

-- ============================================================
-- HITBOX 50
-- ============================================================
local hitboxes = {}
local function createHitbox(model)
    local root = getHRP(model)
    if not root or (hitboxes[model] and hitboxes[model].Parent) then return end
    if hitboxes[model] then pcall(function() hitboxes[model]:Destroy() end) end
    local hb = Instance.new("Part")
    hb.Name = "HitboxPart"
    hb.Size = Vector3.new(50, 50, 50)
    hb.Transparency = 1
    hb.CanCollide = false
    hb.CanQuery = true
    hb.CanTouch = true
    hb.Massless = true
    hb.Anchored = false
    hb.CFrame = root.CFrame
    hb.Parent = model
    local weld = Instance.new("WeldConstraint")
    weld.Part0 = root; weld.Part1 = hb; weld.Parent = hb
    hitboxes[model] = hb
end

local function clearHitboxes()
    for m, hb in pairs(hitboxes) do if hb then pcall(function() hb:Destroy() end) end end
    table.clear(hitboxes)
end

RunService.Heartbeat:Connect(function()
    if not S.Hitbox then
        if next(hitboxes) then clearHitboxes() end
        return
    end
    for _, plr in pairs(Players:GetPlayers()) do
        if plr ~= LocalPlayer and plr.Character then createHitbox(plr.Character) end
    end
    local enemies = Workspace:FindFirstChild("Enemies")
    if enemies then
        for _, npc in pairs(enemies:GetChildren()) do
            if npc:IsA("Model") then createHitbox(npc) end
        end
    end
end)

-- ============================================================
-- TP NEAREST
-- ============================================================
RunService.Heartbeat:Connect(function()
    if not S.TPNearest then return end
    local myRoot = getHRP(LocalPlayer.Character)
    if not myRoot then return end
    local closest, best = nil, 99999
    for _, plr in pairs(Players:GetPlayers()) do
        if plr ~= LocalPlayer and plr.Character and not isInSafeZone(plr) and not isTargetProtected(plr) then
            local root = getHRP(plr.Character)
            local hum = getHum(plr.Character)
            if root and hum and hum.Health > 0 then
                local d = (root.Position - myRoot.Position).Magnitude
                if d < best then best = d; closest = root end
            end
        end
    end
    if closest then
        myRoot.CFrame = closest.CFrame * CFrame.new(0, 3, 5)
        myRoot.AssemblyLinearVelocity = Vector3.zero
    end
end)

-- ============================================================
-- SILENT AIM — CentuDox style
-- ============================================================
local SilentAim = (function()
    local enabled      = false
    local targetState  = {}
    local targetIndex  = 1
    local PREDICTION   = 0.12
    local MAX_DISTANCE = 1000
    local conn         = nil

    local function getLocalCharacter()
        return LocalPlayer.Character
    end

    local function FindTargets(character)
        local origin  = character:GetPivot().Position
        local results = {}

        local function scan(container)
            if not container then return end
            for _, model in ipairs(container:GetChildren()) do
                if model ~= character
                    and model:FindFirstChild("Humanoid")
                    and model.Humanoid.Health > 0 then
                    local root = model:FindFirstChild("HumanoidRootPart")
                    if root and (origin - root.Position).Magnitude <= MAX_DISTANCE then
                        table.insert(results, { Model = model, Root = root })
                    end
                end
            end
        end

        scan(Workspace:FindFirstChild("Enemies"))

        for _, plr in ipairs(Players:GetPlayers()) do
            if plr ~= LocalPlayer and plr.Character then
                local char = plr.Character
                if char ~= character
                    and char:FindFirstChild("Humanoid")
                    and char.Humanoid.Health > 0
                    and not isTargetProtected(plr) then
                    local root = char:FindFirstChild("HumanoidRootPart")
                    if root and (origin - root.Position).Magnitude <= MAX_DISTANCE then
                        table.insert(results, { Model = char, Root = root })
                    end
                end
            end
        end

        return results
    end

    local function UpdateNpcAim()
        if not enabled then
            targetState[targetIndex] = nil
            return
        end

        local character = getLocalCharacter()
        if not character then return end

        local targets = FindTargets(character)
        if #targets == 0 then
            targetState[targetIndex] = nil
            return
        end

        local origin = character:GetPivot().Position
        local closest, best = nil, math.huge
        for _, t in ipairs(targets) do
            local d = (origin - t.Root.Position).Magnitude
            if d < best then best = d; closest = t.Root end
        end

        if not closest then
            targetState[targetIndex] = nil
            return
        end

        local hum = closest.Parent and closest.Parent:FindFirstChildOfClass("Humanoid")
        if hum and hum.WalkSpeed >= 5 then
            targetState[targetIndex] = closest.Position + closest.Velocity * PREDICTION
        else
            targetState[targetIndex] = closest.Position
        end
    end

    local mt          = getrawmetatable(game)
    local oldNamecall = mt.__namecall
    local oldIndex    = mt.__index
    setreadonly(mt, false)

    mt.__namecall = newcclosure(function(self, ...)
        local method = getnamecallmethod()
        local args   = {...}
        if enabled
            and targetState[targetIndex]
            and (method == "FireServer" or method == "InvokeServer") then
            local rewritten = table.pack(table.unpack(args))
            for index, value in pairs(rewritten) do
                if typeof(value) == "Vector3" then
                    rewritten[index] = targetState[targetIndex]
                end
            end
            return oldNamecall(self, table.unpack(rewritten, 1, rewritten.n))
        end
        return oldNamecall(self, ...)
    end)

    mt.__index = newcclosure(function(t, k)
        if enabled and targetState[targetIndex] then
            if k == "Hit"    then return CFrame.new(targetState[targetIndex]) end
            if k == "Target" then return nil end
        end
        return oldIndex(t, k)
    end)

    setreadonly(mt, true)

    function _G.__SONSilentOn()
        enabled = true
        if conn then conn:Disconnect() end
        conn = RunService.RenderStepped:Connect(UpdateNpcAim)
    end

    function _G.__SONSilentOff()
        enabled = false
        if conn then conn:Disconnect(); conn = nil end
        targetState[targetIndex] = nil
    end
end)()

-- ============================================================
-- ESP
-- ============================================================
local espD = {}
local function clearESP()
    for _, d in pairs(espD) do pcall(function() d:Remove() end) end
    table.clear(espD)
end

local function updateESP()
    clearESP()
    if not S.ESP then return end
    local myRoot = getHRP(LocalPlayer.Character)
    if not myRoot then return end
    local cam = Workspace.CurrentCamera
    local myScreen = cam:WorldToViewportPoint(myRoot.Position)
    local myPos2D = Vector2.new(myScreen.X, myScreen.Y)

    for _, plr in pairs(Players:GetPlayers()) do
        if plr ~= LocalPlayer and plr.Character then
            local root = getHRP(plr.Character)
            local hum = getHum(plr.Character)
            if root and hum and hum.Health > 0 then
                local pos, onScreen = cam:WorldToViewportPoint(root.Position)
                local screenPos = Vector2.new(pos.X, pos.Y)
                if onScreen then
                    local dist = (cam.CFrame.Position - root.Position).Magnitude
                    local sizeX = math.clamp(2000 / dist, 10, 100)
                    local sizeY = math.clamp(3800 / dist, 20, 200)
                    local tl = Vector2.new(pos.X - sizeX/2, pos.Y - sizeY/2)
                    local tr = Vector2.new(pos.X + sizeX/2, pos.Y - sizeY/2)
                    local bl = Vector2.new(pos.X - sizeX/2, pos.Y + sizeY/2)
                    local br = Vector2.new(pos.X + sizeX/2, pos.Y + sizeY/2)
                    local function ln(a, b)
                        local l = Drawing.new("Line")
                        l.From = a; l.To = b
                        l.Color = Color3.fromRGB(80, 120, 255)
                        l.Thickness = 1.4
                        l.Visible = true
                        table.insert(espD, l)
                    end
                    ln(tl, tr); ln(tr, br); ln(br, bl); ln(bl, tl)

                    local n = Drawing.new("Text")
                    n.Text = plr.DisplayName or plr.Name
                    n.Size = 13; n.Center = true; n.Outline = true
                    n.Color = Color3.fromRGB(255, 255, 255)
                    n.Position = Vector2.new(pos.X, pos.Y - 40)
                    n.Visible = true
                    table.insert(espD, n)

                    local pvpText = "PvP ON"
                    local pvpColor = Color3.fromRGB(50, 220, 100)

                    if isTargetProtected(plr) then
                        pvpText = "PvP OFF"
                        pvpColor = Color3.fromRGB(230, 70, 90)
                    else
                        local inCombat = false
                        local ic = plr.Character:GetAttribute("InCombat")
                        if ic == true or ic == 1 or ic == "1" then inCombat = true end
                        local icP = plr:GetAttribute("InCombat")
                        if icP == true or icP == 1 or icP == "1" then inCombat = true end

                        if inCombat then
                            pvpText = "IN COMBAT"
                            pvpColor = Color3.fromRGB(240, 180, 60)
                        end
                    end

                    local pvp = Drawing.new("Text")
                    pvp.Text = pvpText
                    pvp.Size = 12; pvp.Center = true; pvp.Outline = true
                    pvp.Color = pvpColor
                    pvp.Position = Vector2.new(pos.X, pos.Y - 56)
                    pvp.Visible = true
                    table.insert(espD, pvp)

                    local hp = math.floor((hum.Health / hum.MaxHealth) * 100)
                    local col = hp <= 25 and Color3.fromRGB(255, 60, 60) or (hp <= 60 and Color3.fromRGB(255, 220, 50) or Color3.fromRGB(50, 220, 100))
                    local t = Drawing.new("Text")
                    t.Text = hp .. "%"; t.Size = 13; t.Center = true; t.Outline = true
                    t.Color = col; t.Position = Vector2.new(pos.X, pos.Y + 26); t.Visible = true
                    table.insert(espD, t)
                end

                local l = Drawing.new("Line")
                l.From = myPos2D; l.To = screenPos
                l.Color = Color3.fromRGB(80, 120, 255)
                l.Thickness = 1.5
                l.Visible = true
                table.insert(espD, l)
            end
        end
    end
end

RunService.RenderStepped:Connect(function()
    if S.ESP then updateESP() else
        if #espD > 0 then clearESP() end
    end
end)

-- ============================================================
-- FOV
-- ============================================================
RunService.RenderStepped:Connect(function()
    if S.FOV then Workspace.CurrentCamera.FieldOfView = 120 end
end)

-- ============================================================
-- NOCLIP
-- ============================================================
local noclipParts = {}
RunService.Stepped:Connect(function()
    if S.NoClip and LocalPlayer.Character then
        for _, p in pairs(LocalPlayer.Character:GetDescendants()) do
            if p:IsA("BasePart") and p.CanCollide then
                p.CanCollide = false
                noclipParts[p] = true
            end
        end
    elseif not S.NoClip then
        for p in pairs(noclipParts) do
            if p and p.Parent then p.CanCollide = true end
        end
        table.clear(noclipParts)
    end
end)

-- ============================================================
-- POPULAR TABS
-- ============================================================

-- ⚡ AURA
createLabel(tabAura, "🎯 Aura multi-alvo (mobs + players)", 0)

createOption(tabAura, "⚡ Fast Attack", 1, false, function(s) S.FastAttack = s end)
createOption(tabAura, "🍎 M1 Fruit", 2, false, function(s) S.FruitM1 = s end)
createOption(tabAura, "🌀 M1 Fruit Void", 3, false, function(s) S.VoidFruitM1 = s end)
createOption(tabAura, "🔫 Gun M1", 4, false, function(s)
    S.DragonM1 = s; _G.G_DragonGunM1 = s
end)
createOption(tabAura, "   Gun: atacar mobs", 5, true, function(s)
    S.DragonAttackMobs = s; _G.G_AttackMobs = s
end)
createOption(tabAura, "   Gun: atacar players", 6, true, function(s)
    S.DragonAttackPlayers = s; _G.G_AttackPlayers = s
end)
createOption(tabAura, "🧲 Bring Mob", 7, false, function(s)
    S.BringMob = s
    if s then startBring() else stopBring() end
end)
createLabel(tabAura, "💡 Gun exige arma com ToolTip = Gun", 8)

-- ⚔️ COMBAT
createOption(tabCombat, "🎯 Aimbot (Silent)", 1, false, function(s)
    S.Aimbot = s
    if s then _G.__SONSilentOn() else _G.__SONSilentOff() end
end)
createOption(tabCombat, "📦 Hitbox 50", 2, false, function(s)
    S.Hitbox = s
    if not s then clearHitboxes() end
end)
createOption(tabCombat, "🌀 TP Nearest", 3, false, function(s) S.TPNearest = s end)
createOption(tabCombat, "🔄 Auto V3", 4, false, function(s) S.AutoV3 = s end)
createOption(tabCombat, "🔄 Auto V4", 5, false, function(s) S.AutoV4 = s end)

-- 👁️ VISUAL
createOption(tabVisual, "👁️ ESP (All + PVP)", 1, false, function(s)
    S.ESP = s
    if not s then clearESP() end
end)
createOption(tabVisual, "🔍 FOV 120", 2, false, function(s)
    S.FOV = s
    if not s then Workspace.CurrentCamera.FieldOfView = 70 end
end)

-- 🛠️ MISC
createOption(tabMisc, "👻 No Clip", 1, false, function(s) S.NoClip = s end)
createOption(tabMisc, "🕊️ Fly V5", 2, false, function(s)
    S.FlyV5 = s
    if s then
        pcall(function()
            loadstring(game:HttpGet("https://pastefy.app/iZTXrNcM/raw", true))()
        end)
    end
end)
createButton(tabMisc, "🔄 Rejoin Server", 3, function()
    game:GetService("TeleportService"):Teleport(game.PlaceId, LocalPlayer)
end)

-- ============================================================
-- FLOATING BALL
-- ============================================================
local Ball = Instance.new("TextButton")
Ball.Name = "SONHubBall"
Ball.Size = UDim2.new(0, 56, 0, 56)
Ball.Position = UDim2.new(0, 20, 0.5, -28)
Ball.BackgroundColor3 = T.ACCENT
Ball.BorderSizePixel = 0
Ball.Text = "🐉"
Ball.TextColor3 = Color3.fromRGB(255, 255, 255)
Ball.Font = Enum.Font.GothamBold
Ball.TextSize = 26
Ball.AutoButtonColor = false
Ball.Visible = false
Ball.ZIndex = 100
Ball.Parent = ScreenGui
Instance.new("UICorner", Ball).CornerRadius = UDim.new(1, 0)

local BallStroke = Instance.new("UIStroke", Ball)
BallStroke.Color = Color3.fromRGB(255, 255, 255)
BallStroke.Thickness = 2.5
BallStroke.Transparency = 0.2

local BallShadow = Instance.new("ImageLabel", Ball)
BallShadow.Size = UDim2.new(1, 6, 1, 6)
BallShadow.Position = UDim2.new(0, -3, 0, -3)
BallShadow.BackgroundTransparency = 1
BallShadow.Image = "rbxassetid://5028857084"
BallShadow.ImageColor3 = Color3.fromRGB(0, 0, 0)
BallShadow.ImageTransparency = 0.6
BallShadow.ScaleType = Enum.ScaleType.Slice
BallShadow.SliceCenter = Rect.new(24, 24, 276, 276)
BallShadow.ZIndex = 99

task.spawn(function()
    while true do
        if Ball.Visible then
            TweenService:Create(BallStroke, TweenInfo.new(1.2, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {Transparency = 0.7}):Play()
            task.wait(1.2)
            TweenService:Create(BallStroke, TweenInfo.new(1.2, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {Transparency = 0.2}):Play()
            task.wait(1.2)
        else
            task.wait(0.5)
        end
    end
end)

-- ============================================================
-- MINIMIZE / OPEN
-- ============================================================
local panelOpen = true

local function openHub()
    if panelOpen then return end
    panelOpen = true
    Ball.Visible = false
    Main.Visible = true
    Main.Size = UDim2.new(0, PANEL_W, 0, 44)
    Main.BackgroundTransparency = 1
    TweenService:Create(Main, TweenInfo.new(0.3, Enum.EasingStyle.Quart), {
        Size = UDim2.new(0, PANEL_W, 0, PANEL_H),
        BackgroundTransparency = 0
    }):Play()
end

local function minimizeHub()
    if not panelOpen then return end
    panelOpen = false
    Main.Visible = false
    Ball.Visible = true
end

Minimize.Activated:Connect(minimizeHub)

-- ============================================================
-- BALL CLICK + DRAG
-- ============================================================
local ballDragging = false
local ballMoved = false
local ballDragStart = nil
local ballStartPos = nil
local BALL_THRESHOLD = IS_MOBILE and 10 or 6

Ball.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
        ballDragging = true
        ballMoved = false
        ballDragStart = input.Position
        ballStartPos = Ball.Position
    end
end)

Ball.InputChanged:Connect(function(input)
    if ballDragging
        and (input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch) then

        local delta = input.Position - ballDragStart
        if not ballMoved and delta.Magnitude > BALL_THRESHOLD then
            ballMoved = true
        end

        Ball.Position = UDim2.new(
            ballStartPos.X.Scale, ballStartPos.X.Offset + delta.X,
            ballStartPos.Y.Scale, ballStartPos.Y.Offset + delta.Y
        )
    end
end)

Ball.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
        ballDragging = false
    end
end)

Ball.MouseButton1Click:Connect(function()
    if not ballMoved then
        openHub()
    end
end)

-- ============================================================
-- DRAG DO MAIN
-- ============================================================
makeDraggable(Main, Header)

-- ============================================================
-- PRONTO
-- ============================================================
print("[SON HUB FINAL BOSS] Carregado — Criado por: lucas_mdyz")
pcall(function()
    StarterGui:SetCore("SendNotification", {
        Title = "🐉 SON HUB FINAL BOSS",
        Text = "Dragonstorm atualizado (20 tiros por rajada)!",
        Duration = 4,
    })
end)
