--[[
    =====================================================
    DS HUB — VERSÃO 3.0 (FUNCIONAL)
    Criador: Davi Scripts
    Compatível: Arceus X / Delta Mobile
    =====================================================
]]

local PLACE_ID_PERMITIDO = 142823291
local YOUTUBE_URL = "https://youtube.com/@daviscripts-d2b?si=eAHPUYQ42jAqatLB"
local DISCORD_URL = "https://discord.gg/EcaPAjbRh"
local LOGO_ID   = "rbxassetid://127834760484622"
local BANNER_ID = "rbxassetid://86220708732426"

if game.PlaceId ~= PLACE_ID_PERMITIDO then
    warn("[DS HUB] Este hub só funciona no Murder Mystery 2.")
    return
end

local Players      = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UIS          = game:GetService("UserInputService")
local RunService   = game:GetService("RunService")
local Workspace    = game:GetService("Workspace")
local Lighting     = game:GetService("Lighting")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local Player    = Players.LocalPlayer
local PlayerGui = Player:WaitForChild("PlayerGui")
local Camera    = Workspace.CurrentCamera

local Config = {
    Version      = "3.0",
    Background   = Color3.fromRGB(5, 10, 24),
    Main         = Color3.fromRGB(9, 17, 38),
    Panel        = Color3.fromRGB(14, 26, 54),
    Accent       = Color3.fromRGB(25, 90, 210),
    AccentLight  = Color3.fromRGB(45, 130, 255),
    Success      = Color3.fromRGB(50, 200, 120),
    Danger       = Color3.fromRGB(220, 60, 60),
    Text         = Color3.fromRGB(240, 245, 255),
    Muted        = Color3.fromRGB(125, 145, 185),
    Animations   = true,
    Notifications = true,
}

-- states dos módulos
local State = {
    ESP = false,
    ESPNames = true,
    ESPDistance = true,
    ESPRole = true,
    Fullbright = false,
    FOVCircle = false,
    FOVRadius = 120,
    Aimbot = false,
    AimbotSmooth = 0.15,
    AimbotTarget = nil,
    Coins = 0,
    CoinGoal = 50,
}

-- helpers
local function Create(class, props, parent)
    local obj = Instance.new(class)
    for k, v in pairs(props) do obj[k] = v end
    obj.Parent = parent
    return obj
end
local function Corner(p, r) Create("UICorner", {CornerRadius = UDim.new(0, r or 8)}, p) end
local function Stroke(p, c, t) Create("UIStroke", {Color = c, Thickness = t or 1}, p) end
local function Animate(obj, props, dur)
    if not Config.Animations then
        for k, v in pairs(props) do obj[k] = v end
        return
    end
    TweenService:Create(obj, TweenInfo.new(dur or 0.2, Enum.EasingStyle.Quint), props):Play()
end

for _, name in ipairs({"DS_HUB", "DS_HUB_FLOAT"}) do
    local o = PlayerGui:FindFirstChild(name); if o then o:Destroy() end
end

local Screen = Create("ScreenGui", {
    Name = "DS_HUB", ResetOnSpawn = false, IgnoreGuiInset = true,
    DisplayOrder = 999, ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
}, PlayerGui)

-- =========================================================
-- NOTIFICAÇÕES
-- =========================================================
local NotifyHolder = Create("Frame", {
    Size = UDim2.fromOffset(270, 200),
    Position = UDim2.new(1, -285, 1, -210),
    BackgroundTransparency = 1,
}, Screen)
Create("UIListLayout", {Padding = UDim.new(0, 7), VerticalAlignment = Enum.VerticalAlignment.Bottom}, NotifyHolder)
local notifyOrder = 0
local function Notify(message, kind)
    if not Config.Notifications then return end
    notifyOrder += 1
    local color = Config.Accent
    if kind == "success" then color = Config.Success
    elseif kind == "error" then color = Config.Danger end
    local frame = Create("Frame", {
        Size = UDim2.new(1, 0, 0, 43), BackgroundColor3 = Config.Panel,
        BorderSizePixel = 0, LayoutOrder = notifyOrder,
    }, NotifyHolder)
    Corner(frame, 8); Stroke(frame, color, 1.3)
    Create("TextLabel", {
        Size = UDim2.new(1, -18, 1, 0), Position = UDim2.fromOffset(10, 0),
        BackgroundTransparency = 1, Text = tostring(message),
        TextColor3 = Config.Text, TextSize = 11,
        Font = Enum.Font.GothamMedium, TextWrapped = true,
        TextXAlignment = Enum.TextXAlignment.Left,
    }, frame)
    task.delay(3, function()
        if frame.Parent then
            Animate(frame, {BackgroundTransparency = 1}, 0.2)
            task.wait(0.2); if frame.Parent then frame:Destroy() end
        end
    end)
end

-- =========================================================
-- LOADING
-- =========================================================
local Loading = Create("Frame", {
    Size = UDim2.fromScale(1, 1), BackgroundColor3 = Config.Background,
    BorderSizePixel = 0, ZIndex = 100,
}, Screen)
local LoadBox = Create("Frame", {
    Size = UDim2.fromOffset(310, 155), Position = UDim2.new(0.5, -155, 0.5, -77),
    BackgroundColor3 = Config.Main, BorderSizePixel = 0, ZIndex = 101,
}, Loading)
Corner(LoadBox, 13); Stroke(LoadBox, Config.Accent, 1.5)
Create("ImageLabel", {
    Size = UDim2.fromOffset(40, 40), Position = UDim2.new(0.5, -20, 0, -20),
    BackgroundTransparency = 1, Image = LOGO_ID,
    ScaleType = Enum.ScaleType.Fit, ZIndex = 102,
}, LoadBox)
Create("TextLabel", {
    Size = UDim2.new(1, 0, 0, 40), Position = UDim2.fromOffset(0, 8),
    BackgroundTransparency = 1, Text = "DS HUB", TextColor3 = Config.Text,
    TextSize = 24, Font = Enum.Font.GothamBold, ZIndex = 102,
}, LoadBox)
local LoadStatus = Create("TextLabel", {
    Size = UDim2.new(1, 0, 0, 22), Position = UDim2.fromOffset(0, 48),
    BackgroundTransparency = 1, Text = "Preparando...", TextColor3 = Config.Muted,
    TextSize = 11, Font = Enum.Font.Gotham, ZIndex = 102,
}, LoadBox)
local BarBg = Create("Frame", {
    Size = UDim2.new(0.8, 0, 0, 13), Position = UDim2.new(0.1, 0, 0, 82),
    BackgroundColor3 = Config.Panel, BorderSizePixel = 0, ZIndex = 102,
}, LoadBox)
Corner(BarBg, 8)
local BarFill = Create("Frame", {
    Size = UDim2.new(0, 0, 1, 0), BackgroundColor3 = Config.Accent,
    BorderSizePixel = 0, ZIndex = 103,
}, BarBg)
Corner(BarFill, 8)
local Percent = Create("TextLabel", {
    Size = UDim2.new(1, 0, 0, 22), Position = UDim2.fromOffset(0, 105),
    BackgroundTransparency = 1, Text = "0%", TextColor3 = Config.AccentLight,
    TextSize = 15, Font = Enum.Font.GothamBold, ZIndex = 102,
}, LoadBox)
local function LoadingStep(v, m)
    LoadStatus.Text = m; Percent.Text = v .. "%"
    Animate(BarFill, {Size = UDim2.new(v/100, 0, 1, 0)}, 0.2)
end
LoadingStep(20,"Verificando jogo...");        task.wait(0.2)
LoadingStep(50,"Preparando módulos...");      task.wait(0.2)
LoadingStep(80,"Carregando interface...");    task.wait(0.2)
LoadingStep(100,"Pronto!");                   task.wait(0.35)
Loading:Destroy()

-- =========================================================
-- JANELA
-- =========================================================
local Main = Create("Frame", {
    Name = "Main_Hub", Size = UDim2.fromOffset(440, 290),
    Position = UDim2.new(0.5, -220, 0.5, -145),
    BackgroundColor3 = Config.Background, BorderSizePixel = 0,
    Visible = true, ClipsDescendants = true,
}, Screen)
Corner(Main, 13); Stroke(Main, Config.Accent, 1.5)

local Header = Create("Frame", {
    Size = UDim2.new(1, 0, 0, 43), BackgroundColor3 = Config.Main,
    BorderSizePixel = 0,
}, Main)
Corner(Header, 12)
Create("ImageLabel", {
    Size = UDim2.fromOffset(28, 28), Position = UDim2.fromOffset(10, 7),
    BackgroundTransparency = 1, Image = LOGO_ID, ScaleType = Enum.ScaleType.Fit,
}, Header)
Create("TextLabel", {
    Size = UDim2.new(0, 200, 1, 0), Position = UDim2.fromOffset(45, 0),
    BackgroundTransparency = 1, Text = "DS HUB", TextColor3 = Config.Text,
    TextSize = 19, Font = Enum.Font.GothamBold,
    TextXAlignment = Enum.TextXAlignment.Left,
}, Header)
local Minimize = Create("TextButton", {
    Size = UDim2.fromOffset(29, 29), Position = UDim2.new(1, -69, 0, 7),
    BackgroundColor3 = Config.Panel, Text = "−", TextColor3 = Config.Text,
    TextSize = 19, Font = Enum.Font.GothamBold, BorderSizePixel = 0,
}, Header)
Corner(Minimize, 7)
local Close = Create("TextButton", {
    Size = UDim2.fromOffset(29, 29), Position = UDim2.new(1, -35, 0, 7),
    BackgroundColor3 = Config.Danger, Text = "X", TextColor3 = Config.Text,
    TextSize = 13, Font = Enum.Font.GothamBold, BorderSizePixel = 0,
}, Header)
Corner(Close, 7)

-- Bolinha
local FloatingButton = Create("ImageButton", {
    Name = "DS_Floating_Logo", Size = UDim2.fromOffset(53, 53),
    Position = UDim2.new(0, 18, 0.5, -26),
    BackgroundColor3 = Config.Main, Image = LOGO_ID,
    ScaleType = Enum.ScaleType.Fit, AutoButtonColor = true,
    Visible = true, BorderSizePixel = 0,
}, Screen)
Corner(FloatingButton, 50); Stroke(FloatingButton, Config.AccentLight, 2)

local ballDragging, ballMoved, ballStart, ballPosition
FloatingButton.InputBegan:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1
    or i.UserInputType == Enum.UserInputType.Touch then
        ballDragging = true; ballMoved = false
        ballStart = i.Position; ballPosition = FloatingButton.Position
    end
end)
UIS.InputChanged:Connect(function(i)
    if ballDragging and (i.UserInputType == Enum.UserInputType.MouseMovement
        or i.UserInputType == Enum.UserInputType.Touch) then
        local d = i.Position - ballStart
        if d.Magnitude > 5 then ballMoved = true end
        FloatingButton.Position = UDim2.new(ballPosition.X.Scale, ballPosition.X.Offset + d.X,
            ballPosition.Y.Scale, ballPosition.Y.Offset + d.Y)
    end
end)
UIS.InputEnded:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1
    or i.UserInputType == Enum.UserInputType.Touch then ballDragging = false end
end)
FloatingButton.Activated:Connect(function()
    if ballMoved then return end
    Main.Visible = not Main.Visible
end)
Minimize.MouseButton1Click:Connect(function()
    Main.Visible = false; FloatingButton.Visible = true
    Notify("Minimizado.", "success")
end)
Close.MouseButton1Click:Connect(function()
    Main.Visible = false; FloatingButton.Visible = true
end)

-- arrastar header
local dragging, dragStart, startPosition
Header.InputBegan:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1
    or i.UserInputType == Enum.UserInputType.Touch then
        dragging = true; dragStart = i.Position; startPosition = Main.Position
    end
end)
UIS.InputChanged:Connect(function(i)
    if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement
        or i.UserInputType == Enum.UserInputType.Touch) then
        local d = i.Position - dragStart
        Main.Position = UDim2.new(startPosition.X.Scale, startPosition.X.Offset + d.X,
            startPosition.Y.Scale, startPosition.Y.Offset + d.Y)
    end
end)
UIS.InputEnded:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1
    or i.UserInputType == Enum.UserInputType.Touch then dragging = false end
end)

-- =========================================================
-- SIDEBAR
-- =========================================================
local Sidebar = Create("ScrollingFrame", {
    Size = UDim2.new(0, 105, 1, -52), Position = UDim2.fromOffset(7, 48),
    BackgroundColor3 = Config.Main, BorderSizePixel = 0,
    ScrollBarThickness = 3, ScrollBarImageColor3 = Config.Accent,
    AutomaticCanvasSize = Enum.AutomaticSize.Y, CanvasSize = UDim2.new(),
}, Main)
Corner(Sidebar, 9)
Create("UIPadding", {PaddingTop = UDim.new(0,8), PaddingLeft = UDim.new(0,6),
    PaddingRight = UDim.new(0,6), PaddingBottom = UDim.new(0,8)}, Sidebar)
Create("UIListLayout", {Padding = UDim.new(0,6), SortOrder = Enum.SortOrder.LayoutOrder}, Sidebar)

local Content = Create("Frame", {
    Size = UDim2.new(1, -125, 1, -55), Position = UDim2.fromOffset(120, 48),
    BackgroundTransparency = 1,
}, Main)
local Pages, TabButtons = {}, {}
local function CreatePage(n)
    local p = Create("ScrollingFrame", {
        Name = n, Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1,
        BorderSizePixel = 0, ScrollBarThickness = 3,
        ScrollBarImageColor3 = Config.Accent,
        AutomaticCanvasSize = Enum.AutomaticSize.Y, CanvasSize = UDim2.new(),
        Visible = false,
    }, Content)
    Create("UIListLayout", {Padding = UDim.new(0,6), SortOrder = Enum.SortOrder.LayoutOrder}, p)
    Create("UIPadding", {PaddingRight = UDim.new(0,6), PaddingBottom = UDim.new(0,6)}, p)
    Pages[n] = p; return p
end
local function CreateTab(n)
    local b = Create("TextButton", {
        Size = UDim2.new(1,0,0,32), BackgroundColor3 = Config.Panel,
        Text = n, TextColor3 = Config.Muted, TextSize = 10,
        Font = Enum.Font.GothamBold, BorderSizePixel = 0,
    }, Sidebar)
    Corner(b, 7); TabButtons[n] = b
    b.MouseButton1Click:Connect(function()
        for pn, pp in pairs(Pages) do pp.Visible = (pn == n) end
        for tn, tb in pairs(TabButtons) do
            tb.BackgroundColor3 = (tn == n) and Config.Accent or Config.Panel
            tb.TextColor3 = (tn == n) and Config.Text or Config.Muted
        end
    end)
    return b
end
local function Section(p, t)
    return Create("TextLabel", {
        Size = UDim2.new(1,0,0,23), BackgroundTransparency = 1,
        Text = t, TextColor3 = Config.Text, TextSize = 12,
        Font = Enum.Font.GothamBold, TextXAlignment = Enum.TextXAlignment.Left,
    }, p)
end
local function Info(p, m)
    return Create("TextLabel", {
        Size = UDim2.new(1,0,0,22), BackgroundTransparency = 1,
        Text = m, TextColor3 = Config.Muted, TextSize = 10,
        Font = Enum.Font.Gotham, TextWrapped = true,
        TextXAlignment = Enum.TextXAlignment.Left,
    }, p)
end
local function Button(p, title, cb)
    local b = Create("TextButton", {
        Size = UDim2.new(1,0,0,32), BackgroundColor3 = Config.Panel,
        Text = title, TextColor3 = Config.Text, TextSize = 10,
        Font = Enum.Font.GothamBold, BorderSizePixel = 0,
    }, p)
    Corner(b, 7)
    b.MouseButton1Click:Connect(function()
        local ok, err = pcall(cb)
        if not ok then warn("[DS HUB] " .. tostring(err)); Notify("Erro.", "error") end
    end)
    return b
end
local function Toggle(p, title, default, cb)
    local row = Create("Frame", {
        Size = UDim2.new(1,0,0,38), BackgroundColor3 = Config.Panel,
        BorderSizePixel = 0,
    }, p)
    Corner(row, 7)
    Create("TextLabel", {
        Size = UDim2.new(1,-65,1,0), Position = UDim2.fromOffset(9,0),
        BackgroundTransparency = 1, Text = title, TextColor3 = Config.Text,
        TextSize = 10, Font = Enum.Font.GothamMedium,
        TextXAlignment = Enum.TextXAlignment.Left,
    }, row)
    local active = default == true
    local switch = Create("TextButton", {
        Size = UDim2.fromOffset(38,20), Position = UDim2.new(1,-47,0.5,-10),
        BackgroundColor3 = active and Config.Accent or Color3.fromRGB(35,40,55),
        Text = "", BorderSizePixel = 0, AutoButtonColor = false,
    }, row)
    Corner(switch, 12)
    local knob = Create("Frame", {
        Size = UDim2.fromOffset(14,14),
        Position = active and UDim2.new(1,-17,0,3) or UDim2.fromOffset(3,3),
        BackgroundColor3 = Config.Text, BorderSizePixel = 0,
    }, switch)
    Corner(knob, 10)
    local function SetState(v)
        active = v
        Animate(switch, {BackgroundColor3 = active and Config.Accent or Color3.fromRGB(35,40,55)}, 0.15)
        Animate(knob, {Position = active and UDim2.new(1,-17,0,3) or UDim2.fromOffset(3,3)}, 0.15)
        if cb then pcall(cb, active) end
    end
    switch.MouseButton1Click:Connect(function()
        SetState(not active)
    end)
    return SetState
end

-- =========================================================
-- BOTÕES FLUTUANTES
-- =========================================================
local FloatScreen = Create("ScreenGui", {
    Name = "DS_HUB_FLOAT", ResetOnSpawn = false, IgnoreGuiInset = true,
    DisplayOrder = 998, ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
}, PlayerGui)
local FloatButtons = {}

local function RegistrarBotaoFlutuante(nome, acao)
    if FloatButtons[nome] then Notify("'"..nome.."' já fixado.", "error"); return end
    local btn = Create("TextButton", {
        Name = "Float_"..nome, Size = UDim2.fromOffset(140,36),
        Position = UDim2.new(0,15,0,15 + (#FloatButtons*42)),
        BackgroundColor3 = Config.Panel, Text = nome, TextColor3 = Config.Text,
        TextSize = 10, Font = Enum.Font.GothamBold, BorderSizePixel = 0,
        AutoButtonColor = false,
    }, FloatScreen)
    Corner(btn, 8); Stroke(btn, Config.AccentLight, 1.2)
    local dfb, sfb, pfb, mfb = false, nil, nil, false
    btn.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1
        or i.UserInputType == Enum.UserInputType.Touch then
            dfb = true; mfb = false; sfb = i.Position; pfb = btn.Position
        end
    end)
    UIS.InputChanged:Connect(function(i)
        if dfb and (i.UserInputType == Enum.UserInputType.MouseMovement
            or i.UserInputType == Enum.UserInputType.Touch) then
            local d = i.Position - sfb
            if d.Magnitude > 5 then mfb = true end
            btn.Position = UDim2.new(pfb.X.Scale, pfb.X.Offset + d.X, pfb.Y.Scale, pfb.Y.Offset + d.Y)
        end
    end)
    UIS.InputEnded:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1
        or i.UserInputType == Enum.UserInputType.Touch then dfb = false end
    end)
    btn.Activated:Connect(function()
        if mfb then return end
        local ok, err = pcall(acao)
        if not ok then warn("[DS FLOAT] "..tostring(err)); Notify("Erro.", "error") end
    end)
    local xB = Create("TextButton", {
        Size = UDim2.fromOffset(16,16), Position = UDim2.new(1,-20,0,-6),
        BackgroundColor3 = Config.Danger, Text = "×", TextColor3 = Config.Text,
        TextSize = 11, Font = Enum.Font.GothamBold, BorderSizePixel = 0, ZIndex = 3,
    }, btn)
    Corner(xB, 8)
    xB.MouseButton1Click:Connect(function()
        btn:Destroy(); FloatButtons[nome] = nil
        Notify("'"..nome.."' removido.", "success")
    end)
    FloatButtons[nome] = btn
    Notify("'"..nome.."' fixado.", "success")
end

local function ButtonWithPin(parent, title, cb, floatAction)
    local w = Create("Frame", {
        Size = UDim2.new(1,0,0,34), BackgroundColor3 = Config.Panel, BorderSizePixel = 0,
    }, parent)
    Corner(w, 7)
    local mb = Create("TextButton", {
        Size = UDim2.new(1,-38,1,0), BackgroundColor3 = Config.Panel,
        Text = title, TextColor3 = Config.Text, TextSize = 10,
        Font = Enum.Font.GothamBold, BorderSizePixel = 0,
    }, w)
    Corner(mb, 7)
    mb.MouseButton1Click:Connect(function()
        if cb then local ok = pcall(cb); if not ok then Notify("Erro.","error") end end
    end)
    local pb = Create("TextButton", {
        Size = UDim2.fromOffset(34,34), Position = UDim2.new(1,-36,0,0),
        BackgroundColor3 = Config.Accent, Text = "📌", TextColor3 = Config.Text,
        TextSize = 13, BorderSizePixel = 0,
    }, w)
    Corner(pb, 7)
    pb.MouseButton1Click:Connect(function()
        if FloatButtons[title] then
            FloatButtons[title]:Destroy(); FloatButtons[title] = nil
            Notify("'"..title.."' removido.", "success")
        else
            RegistrarBotaoFlutuante(title, floatAction or cb)
        end
    end)
    return w
end

-- =========================================================
-- SISTEMA ESP (Highlight + Billboard)
-- =========================================================
local ESPFolder = Create("Folder", {Name = "DS_ESP"}, Camera)
local espData = {}

local function getRoleColor(plr)
    local char = plr.Character
    if not char then return Color3.fromRGB(180, 180, 180), "?" end
    local backpack = plr:FindFirstChild("Backpack")
    if backpack then
        if backpack:FindFirstChild("Knife") then return Color3.fromRGB(220, 60, 60), "Murder" end
        if backpack:FindFirstChild("Gun") or backpack:FindFirstChild("Revolver") then
            return Color3.fromRGB(45, 130, 255), "Sheriff"
        end
    end
    return Color3.fromRGB(50, 200, 120), "Innocent"
end

local function createESPFor(plr)
    if plr == Player then return end
    if espData[plr] then return end
    local data = {highlight = nil, billboard = nil, label = nil}

    local function build()
        if not State.ESP then return end
        local char = plr.Character
        if not char then return end
        local hrp = char:FindFirstChild("HumanoidRootPart")
        if not hrp then return end

        local hl = Instance.new("Highlight")
        hl.Name = "DS_HL_" .. plr.Name
        hl.FillColor, hl.OutlineColor = getRoleColor(plr)
        hl.FillTransparency = 0.6
        hl.OutlineTransparency = 0
        hl.DepthMode = Enum.HighlightDepthMode.Occluded
        hl.Adornee = char
        hl.Parent = ESPFolder
        data.highlight = hl

        local bb = Instance.new("BillboardGui")
        bb.Name = "DS_BB_" .. plr.Name
        bb.Size = UDim2.fromOffset(200, 40)
        bb.StudsOffset = Vector3.new(0, 3, 0)
        bb.AlwaysOnTop = true
        bb.Parent = hrp

        local lbl = Instance.new("TextLabel")
        lbl.Size = UDim2.fromScale(1, 1)
        lbl.BackgroundTransparency = 1
        lbl.TextColor3 = Config.Text
        lbl.TextStrokeTransparency = 0
        lbl.TextSize = 13
        lbl.Font = Enum.Font.GothamBold
        lbl.Text = plr.Name
        lbl.Parent = bb
        data.billboard = bb
        data.label = lbl
    end

    build()
    local cConn = plr.CharacterAdded:Connect(function() task.wait(0.5); build() end)
    data.charConn = cConn
    espData[plr] = data
end

local function removeESPFor(plr)
    local d = espData[plr]
    if not d then return end
    if d.highlight then d.highlight:Destroy() end
    if d.billboard then d.billboard:Destroy() end
    if d.charConn then d.charConn:Disconnect() end
    espData[plr] = nil
end

local function refreshAllESP()
    for _, plr in ipairs(Players:GetPlayers()) do
        if State.ESP then createESPFor(plr) else removeESPFor(plr) end
    end
end

Players.PlayerAdded:Connect(function(p) if State.ESP then createESPFor(p) end end)
Players.PlayerRemoving:Connect(function(p) removeESPFor(p) end)

-- Loop para atualizar ESP (distância + role)
RunService.RenderStepped:Connect(function()
    if not State.ESP then return end
    for plr, d in pairs(espData) do
        if d.label and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
            local roleColor, roleName = getRoleColor(plr)
            if d.highlight then
                d.highlight.FillColor = roleColor
                d.highlight.OutlineColor = roleColor
            end
            local parts = {}
            if State.ESPNames then table.insert(parts, plr.Name) end
            if State.ESPRole then table.insert(parts, roleName) end
            if State.ESPDistance then
                local myChar = Player.Character
                if myChar and myChar:FindFirstChild("HumanoidRootPart") then
                    local dist = math.floor((myChar.HumanoidRootPart.Position - plr.Character.HumanoidRootPart.Position).Magnitude)
                    table.insert(parts, "[" .. dist .. "m]")
                end
            end
            d.label.Text = table.concat(parts, " ")
        end
    end
end)

-- =========================================================
-- FOV CIRCLE + AIMBOT (câmera suave)
-- =========================================================
local FOVGui = Create("ScreenGui", {
    Name = "DS_FOV", ResetOnSpawn = false,
    IgnoreGuiInset = true, DisplayOrder = 997,
}, PlayerGui)
local FOVCircle = Create("Frame", {
    Size = UDim2.fromOffset(State.FOVRadius*2, State.FOVRadius*2),
    Position = UDim2.new(0.5, -State.FOVRadius, 0.5, -State.FOVRadius),
    BackgroundTransparency = 1,
    Visible = false,
}, FOVGui)
local fovStroke = Create("UIStroke", {Color = Config.AccentLight, Thickness = 2}, FOVCircle)
Create("UICorner", {CornerRadius = UDim.new(1, 0)}, FOVCircle)

local function updateFOVPosition()
    local pos = UIS:GetMouseLocation()
    FOVCircle.Position = UDim2.fromOffset(pos.X - State.FOVRadius, pos.Y - State.FOVRadius)
end

RunService.RenderStepped:Connect(function()
    if State.FOVCircle or State.Aimbot then
        FOVCircle.Visible = true
        FOVCircle.Size = UDim2.fromOffset(State.FOVRadius*2, State.FOVRadius*2)
        updateFOVPosition()
    else
        FOVCircle.Visible = false
    end
end)

local function findClosestInFOV()
    local mouse = UIS:GetMouseLocation()
    local closest, closestDist = nil, State.FOVRadius
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= Player and plr.Character then
            local hrp = plr.Character:FindFirstChild("HumanoidRootPart")
            local hum = plr.Character:FindFirstChildOfClass("Humanoid")
            if hrp and hum and hum.Health > 0 then
                local screenPos, onScreen = Camera:WorldToViewportPoint(hrp.Position)
                if onScreen then
                    local d = (Vector2.new(screenPos.X, screenPos.Y) - Vector2.new(mouse.X, mouse.Y)).Magnitude
                    if d < closestDist then closest = hrp; closestDist = d end
                end
            end
        end
    end
    return closest
end

RunService.RenderStepped:Connect(function()
    if State.Aimbot then
        local target = findClosestInFOV()
        State.AimbotTarget = target
        if target then
            local goal = CFrame.new(Camera.CFrame.Position, target.Position)
            Camera.CFrame = Camera.CFrame:Lerp(goal, State.AimbotSmooth)
        end
    end
end)

-- =========================================================
-- CONTADOR DE MOEDAS VIA TOUCHED
-- =========================================================
local function hookCoin(part)
    if part:GetAttribute("DS_Hooked") then return end
    part:SetAttribute("DS_Hooked", true)
    part.Touched:Connect(function(hit)
        local hum = hit.Parent and hit.Parent:FindFirstChildOfClass("Humanoid")
        if hum and hum.Parent == Player.Character then
            if part:GetAttribute("DS_Coletada") then return end
            part:SetAttribute("DS_Coletada", true)
            State.Coins += 1
            Notify("Moeda! Total: " .. State.Coins, "success")
            if State.Coins >= State.CoinGoal then
                Notify("Meta atingida: " .. State.CoinGoal .. " moedas!", "success")
            end
        end
    end)
end

Workspace.DescendantAdded:Connect(function(obj)
    if obj:IsA("BasePart") and (obj.Name:lower():find("coin") or obj.Name:lower():find("moeda")) then
        hookCoin(obj)
    end
end)
for _, obj in ipairs(Workspace:GetDescendants()) do
    if obj:IsA("BasePart") and (obj.Name:lower():find("coin") or obj.Name:lower():find("moeda")) then
        hookCoin(obj)
    end
end

-- =========================================================
-- ABAS
-- =========================================================
CreateTab("Main")
CreateTab("ESP")
CreateTab("Farm")
CreateTab("Aimbot")
CreateTab("Player")
CreateTab("Settings")
CreateTab("About")

local MainPage     = CreatePage("Main")
local ESPPage      = CreatePage("ESP")
local FarmPage     = CreatePage("Farm")
local AimbotPage   = CreatePage("Aimbot")
local PlayerPage   = CreatePage("Player")
local SettingsPage = CreatePage("Settings")
local AboutPage    = CreatePage("About")

-- MAIN
Section(MainPage, "DAVI SCRIPTS")
local Banner = Create("ImageLabel", {
    Size = UDim2.new(1,0,0,85), BackgroundColor3 = Config.Panel,
    Image = BANNER_ID, ScaleType = Enum.ScaleType.Crop, BorderSizePixel = 0,
}, MainPage)
Corner(Banner, 8); Stroke(Banner, Config.Accent, 1)
Section(MainPage, "Informações")
Info(MainPage, "Jogador: " .. Player.Name)
Info(MainPage, "Versão: " .. Config.Version)
Info(MainPage, "Place ID: " .. tostring(game.PlaceId))
ButtonWithPin(MainPage, "Notificação de teste", function()
    Notify("DS HUB ok!", "success")
end)

-- ESP
Section(ESPPage, "ESP")
Toggle(ESPPage, "Ativar ESP", false, function(s)
    State.ESP = s; refreshAllESP()
    Notify("ESP: " .. (s and "ON" or "OFF"), s and "success" or nil)
end)
Toggle(ESPPage, "Mostrar nome", true, function(s) State.ESPNames = s end)
Toggle(ESPPage, "Mostrar distância", true, function(s) State.ESPDistance = s end)
Toggle(ESPPage, "Mostrar papel (Murder/Sheriff/Innocent)", true, function(s) State.ESPRole = s end)

-- FARM
Section(FarmPage, "Contador de Moedas")
Info(FarmPage, "Coletadas: " .. State.Coins)
Button(FarmPage, "Resetar contador", function()
    State.Coins = 0
    Notify("Contador resetado.", "success")
end)
Button(FarmPage, "Mostrar total", function()
    Notify("Moedas: " .. State.Coins .. " / " .. State.CoinGoal)
end)
Button(FarmPage, "Definir meta 100", function()
    State.CoinGoal = 100
    Notify("Meta: 100", "success")
end)
Button(FarmPage, "Definir meta 250", function()
    State.CoinGoal = 250
    Notify("Meta: 250", "success")
end)

-- AIMBOT
Section(AimbotPage, "Aimbot (câmera suave)")
Toggle(AimbotPage, "Mostrar FOV Circle", false, function(s)
    State.FOVCircle = s
end)
Toggle(AimbotPage, "Ativar Aimbot", false, function(s)
    State.Aimbot = s
    Notify("Aimbot: " .. (s and "ON" or "OFF"), s and "success" or nil)
end)
Button(AimbotPage, "FOV 80", function()
    State.FOVRadius = 80
    Notify("FOV = 80", "success")
end)
Button(AimbotPage, "FOV 120 (padrão)", function()
    State.FOVRadius = 120
    Notify("FOV = 120", "success")
end)
Button(AimbotPage, "FOV 180", function()
    State.FOVRadius = 180
    Notify("FOV = 180", "success")
end)
Button(AimbotPage, "Smooth rápido (0.35)", function()
    State.AimbotSmooth = 0.35
    Notify("Smooth rápido", "success")
end)
Button(AimbotPage, "Smooth suave (0.08)", function()
    State.AimbotSmooth = 0.08
    Notify("Smooth suave", "success")
end)

-- PLAYER
Section(PlayerPage, "Jogador")
Info(PlayerPage, "Configurações do personagem.")
local function getHum()
    return Player.Character and Player.Character:FindFirstChildOfClass("Humanoid")
end
ButtonWithPin(PlayerPage, "WalkSpeed 30", function()
    local h = getHum(); if h then h.WalkSpeed = 30; Notify("WS 30","success") end
end)
ButtonWithPin(PlayerPage, "WalkSpeed 60", function()
    local h = getHum(); if h then h.WalkSpeed = 60; Notify("WS 60","success") end
end)
ButtonWithPin(PlayerPage, "WalkSpeed normal (16)", function()
    local h = getHum(); if h then h.WalkSpeed = 16; Notify("WS 16","success") end
end)
ButtonWithPin(PlayerPage, "JumpPower 100", function()
    local h = getHum(); if h then h.JumpPower = 100; Notify("JP 100","success") end
end)
ButtonWithPin(PlayerPage, "JumpPower normal (50)", function()
    local h = getHum(); if h then h.JumpPower = 50; Notify("JP 50","success") end
end)
ButtonWithPin(PlayerPage, "Fullbright ON", function()
    Lighting.Brightness = 3
    Lighting.Ambient = Color3.fromRGB(200,200,200)
    Lighting.OutdoorAmbient = Color3.fromRGB(200,200,200)
    Notify("Fullbright ON", "success")
end)
Button(PlayerPage, "Fullbright OFF", function()
    Lighting.Brightness = 2
    Lighting.Ambient = Color3.fromRGB(70,70,70)
    Lighting.OutdoorAmbient = Color3.fromRGB(128,128,128)
    Notify("Fullbright OFF", "success")
end)

-- SETTINGS
Section(SettingsPage, "Configurações")
Toggle(SettingsPage, "Ativar animações", true, function(s) Config.Animations = s end)
Toggle(SettingsPage, "Ativar notificações", true, function(s) Config.Notifications = s end)
Button(SettingsPage, "Restaurar padrão", function()
    Config.Animations = true; Config.Notifications = true
    Notify("Padrão restaurado.", "success")
end)
Section(SettingsPage, "Botões Flutuantes")
Button(SettingsPage, "Remover todos fixos", function()
    local c = 0
    for _, b in pairs(FloatButtons) do b:Destroy(); c += 1 end
    FloatButtons = {}
    Notify(c .. " removido(s).", "success")
end)

-- ABOUT
Section(AboutPage, "DS HUB — DAVI SCRIPTS")
Info(AboutPage, "Versão: " .. Config.Version)
Info(AboutPage, "MM2 Hub • Arceus X / Delta")
Button(AboutPage, "Copiar YouTube", function()
    if type(setclipboard) == "function" then
        pcall(setclipboard, YOUTUBE_URL)
        Notify("YouTube copiado!", "success")
    else Notify(YOUTUBE_URL) end
end)
Button(AboutPage, "Copiar Discord", function()
    if type(setclipboard) == "function" then
        pcall(setclipboard, DISCORD_URL)
        Notify("Discord copiado!", "success")
    else Notify(DISCORD_URL) end
end)

-- =========================================================
-- INICIAL
-- =========================================================
Pages.Main.Visible = true
TabButtons.Main.BackgroundColor3 = Config.Accent
TabButtons.Main.TextColor3 = Config.Text

Notify("DS HUB 3.0 carregado!", "success")
print("[DS HUB] Versão " .. Config.Version .. " pronta.")
