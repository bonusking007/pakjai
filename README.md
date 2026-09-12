-- v1.12 RGB + Spin

local Players = game:GetService("Players")
local CoreGui = game:GetService("CoreGui")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local VIM = game:GetService("VirtualInputManager")
local GuiService = game:GetService("GuiService")
local StarterGui = game:GetService("StarterGui")

local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

local env = (getgenv and getgenv()) or _G

if env.KEYEYS_CLEANUP then
    pcall(env.KEYEYS_CLEANUP)
end

pcall(function()
    local old = CoreGui:FindFirstChild("KEYEYS_UI")
    if old then
        old:Destroy()
    end
end)

local originalMaxZoom = LocalPlayer.CameraMaxZoomDistance
local originalOcclusion = LocalPlayer.DevCameraOcclusionMode

local selectedPlayer
local spectatingPlayer

local espEnabled = false
local nameEnabled = false
local espAllEnabled = false
local voiceESPEnabled = false

local camNoclipEnabled = false
local bypassNoclipEnabled = false
local bypassInfjumpEnabled = false
local jumpAirEnabled = false
local jumpAirHoverY = nil
local jumpAirOriginalJumpEnabled = nil
local flySpeed = 50
local rgbPlayerEnabled = false
local spinEnabled = false
local spinSpeed = 100
local rgbOriginalColors = {}
local spinOriginalAutoRotate = nil

local autoFishEnabled = false
local floatLoopEnabled = false

local tpFloatEnabled = true
local tpHitboxEnabled = false

local anchorEnabled = false
local lockMouseEnabled = false
local lockScreenEnabled = false

local selectingCastPosition = false
local castPosition
local lockedCameraCFrame

local closed = false

local lastCast = 0
local rodNoFloatSince = nil
local noRodNotified = false

local CAST_DELAY = 3.5
local ROD_STUCK_TIMEOUT = 10

local connections = {}
local espObjects = {}
local voiceESPObjects = {}
local floatESPObjects = {}
local noclipParts = {}

local floatTarget = Vector3.new(
    -271.793212890625,
    57.23524856567383,
    261.2383728027344
)

local keybinds = {
    AutoFish = Enum.KeyCode.F6,
    FloatLoop = Enum.KeyCode.F7,
    Anchor = Enum.KeyCode.F8,
    LockMouse = Enum.KeyCode.F9,
    LockScreen = Enum.KeyCode.F10
}

local bindingTarget
local bindButtons = {}

local function connect(signal, callback)
    local c = signal:Connect(callback)
    table.insert(connections, c)
    return c
end

local Gui = Instance.new("ScreenGui")
Gui.Name = "KEYEYS_UI"
Gui.ResetOnSpawn = false
Gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
Gui.Parent = CoreGui

local Main = Instance.new("Frame")
Main.Size = UDim2.fromOffset(420, 390)
Main.Position = UDim2.new(0.5, -210, 0.5, -195)
Main.BackgroundColor3 = Color3.fromRGB(20, 20, 24)
Main.BorderSizePixel = 0
Main.Parent = Gui

Instance.new("UICorner", Main).CornerRadius = UDim.new(0, 9)

local MainStroke = Instance.new("UIStroke")
MainStroke.Color = Color3.fromRGB(60, 60, 70)
MainStroke.Thickness = 1
MainStroke.Parent = Main

local Top = Instance.new("Frame")
Top.Size = UDim2.new(1, 0, 0, 45)
Top.BackgroundColor3 = Color3.fromRGB(28, 28, 34)
Top.BorderSizePixel = 0
Top.Parent = Main

Instance.new("UICorner", Top).CornerRadius = UDim.new(0, 9)

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, -100, 1, 0)
Title.Position = UDim2.fromOffset(14, 0)
Title.BackgroundTransparency = 1
Title.Text = "ไอตั้กกี่ขี้ระเบิดหีไอตั้กบันนี้ V.2 Added fly bypassed Noknight"
Title.TextColor3 = Color3.fromRGB(240, 240, 245)
Title.TextSize = 17
Title.Font = Enum.Font.GothamBold
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = Top

local Minimize = Instance.new("TextButton")
Minimize.Size = UDim2.fromOffset(34, 28)
Minimize.Position = UDim2.new(1, -78, 0, 8)
Minimize.BackgroundColor3 = Color3.fromRGB(48, 48, 56)
Minimize.BorderSizePixel = 0
Minimize.Text = "—"
Minimize.TextColor3 = Color3.new(1, 1, 1)
Minimize.TextSize = 18
Minimize.Parent = Top

Instance.new("UICorner", Minimize).CornerRadius = UDim.new(0, 6)

local Close = Instance.new("TextButton")
Close.Size = UDim2.fromOffset(34, 28)
Close.Position = UDim2.new(1, -40, 0, 8)
Close.BackgroundColor3 = Color3.fromRGB(145, 45, 50)
Close.BorderSizePixel = 0
Close.Text = "×"
Close.TextColor3 = Color3.new(1, 1, 1)
Close.TextSize = 21
Close.Parent = Top

Instance.new("UICorner", Close).CornerRadius = UDim.new(0, 6)

local Sidebar = Instance.new("Frame")
Sidebar.Size = UDim2.new(0, 110, 1, -55)
Sidebar.Position = UDim2.fromOffset(7, 50)
Sidebar.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
Sidebar.BorderSizePixel = 0
Sidebar.Parent = Main

Instance.new("UICorner", Sidebar).CornerRadius = UDim.new(0, 7)

local SidebarLayout = Instance.new("UIListLayout")
SidebarLayout.Padding = UDim.new(0, 5)
SidebarLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
SidebarLayout.Parent = Sidebar

local SidebarPadding = Instance.new("UIPadding")
SidebarPadding.PaddingTop = UDim.new(0, 7)
SidebarPadding.Parent = Sidebar

local Content = Instance.new("Frame")
Content.Size = UDim2.new(1, -128, 1, -55)
Content.Position = UDim2.fromOffset(121, 50)
Content.BackgroundTransparency = 1
Content.Parent = Main

local Tabs = {}
local TabButtons = {}

local function createTab(name)
    local page = Instance.new("Frame")
    page.Name = name
    page.Size = UDim2.fromScale(1, 1)
    page.BackgroundTransparency = 1
    page.Visible = false
    page.Parent = Content

    Tabs[name] = page

    local b = Instance.new("TextButton")
    b.Size = UDim2.new(1, -10, 0, 36)
    b.BackgroundColor3 = Color3.fromRGB(35, 35, 42)
    b.BorderSizePixel = 0
    b.Text = name
    b.TextColor3 = Color3.fromRGB(205, 205, 215)
    b.TextSize = 13
    b.Font = Enum.Font.Gotham
    b.Parent = Sidebar

    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)

    TabButtons[name] = b

    b.MouseButton1Click:Connect(function()
        for tabName, tab in pairs(Tabs) do
            tab.Visible = tabName == name
        end

        for tabName, btn in pairs(TabButtons) do
            btn.BackgroundColor3 =
                tabName == name
                and Color3.fromRGB(55, 55, 68)
                or Color3.fromRGB(35, 35, 42)
        end
    end)

    return page
end

local PlayersTab = createTab("Players")
local VCTab = createTab("VC Bypass")
local MiscTab = createTab("Misc")
local FishingTab = createTab("Fishing")
local FEScriptsTab = createTab("FE Scripts")
local CreditTab = createTab("Credit")

local function label(parent, text, position, size)
    local l = Instance.new("TextLabel")

    l.Size = size or UDim2.new(1, 0, 0, 30)
    l.Position = position or UDim2.new()
    l.BackgroundTransparency = 1
    l.Text = text
    l.TextColor3 = Color3.fromRGB(230, 230, 235)
    l.TextSize = 14
    l.Font = Enum.Font.Gotham
    l.TextXAlignment = Enum.TextXAlignment.Left
    l.Parent = parent

    return l
end

local function button(parent, text, position, size)
    local b = Instance.new("TextButton")

    b.Size = size or UDim2.new(1, 0, 0, 36)
    b.Position = position or UDim2.new()
    b.BackgroundColor3 = Color3.fromRGB(40, 40, 48)
    b.BorderSizePixel = 0
    b.Text = text
    b.TextColor3 = Color3.fromRGB(240, 240, 245)
    b.TextSize = 13
    b.Font = Enum.Font.Gotham
    b.Parent = parent

    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)

    return b
end

local function textbox(parent, text, position, size)
    local box = Instance.new("TextBox")

    box.Size = size or UDim2.new(1, 0, 0, 36)
    box.Position = position or UDim2.new()
    box.BackgroundColor3 = Color3.fromRGB(35, 35, 42)
    box.BorderSizePixel = 0
    box.Text = text
    box.ClearTextOnFocus = false
    box.TextColor3 = Color3.fromRGB(240, 240, 245)
    box.PlaceholderColor3 = Color3.fromRGB(140, 140, 150)
    box.TextSize = 13
    box.Font = Enum.Font.Gotham
    box.Parent = parent

    Instance.new("UICorner", box).CornerRadius = UDim.new(0, 6)

    return box
end

local function getCharacter()
    return LocalPlayer.Character
end

local function getHumanoid(player)
    local character = player and player.Character

    if not character then
        return
    end

    return character:FindFirstChildOfClass("Humanoid")
end

-- Cast Marker

local CastMarker = Instance.new("Frame")
CastMarker.Name = "CastMarker"
CastMarker.Size = UDim2.fromOffset(18, 18)
CastMarker.AnchorPoint = Vector2.new(0.5, 0.5)
CastMarker.BackgroundColor3 = Color3.fromRGB(255, 70, 70)
CastMarker.BackgroundTransparency = 0.15
CastMarker.BorderSizePixel = 0
CastMarker.Visible = false
CastMarker.ZIndex = 100
CastMarker.Parent = Gui

Instance.new("UICorner", CastMarker).CornerRadius = UDim.new(1, 0)

local CastMarkerStroke = Instance.new("UIStroke")
CastMarkerStroke.Color = Color3.fromRGB(255, 255, 255)
CastMarkerStroke.Thickness = 2
CastMarkerStroke.Parent = CastMarker

local MarkerCenter = Instance.new("Frame")
MarkerCenter.Size = UDim2.fromOffset(4, 4)
MarkerCenter.AnchorPoint = Vector2.new(0.5, 0.5)
MarkerCenter.Position = UDim2.fromScale(0.5, 0.5)
MarkerCenter.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
MarkerCenter.BorderSizePixel = 0
MarkerCenter.ZIndex = 101
MarkerCenter.Parent = CastMarker

Instance.new("UICorner", MarkerCenter).CornerRadius = UDim.new(1, 0)

local CastMarkerText = Instance.new("TextLabel")
CastMarkerText.Size = UDim2.fromOffset(90, 22)
CastMarkerText.AnchorPoint = Vector2.new(0.5, 1)
CastMarkerText.Position = UDim2.new(0.5, 0, 0, -5)
CastMarkerText.BackgroundColor3 = Color3.fromRGB(20, 20, 24)
CastMarkerText.BackgroundTransparency = 0.2
CastMarkerText.BorderSizePixel = 0
CastMarkerText.Text = "CAST"
CastMarkerText.TextColor3 = Color3.fromRGB(255, 255, 255)
CastMarkerText.TextSize = 11
CastMarkerText.Font = Enum.Font.GothamBold
CastMarkerText.ZIndex = 101
CastMarkerText.Parent = CastMarker

Instance.new("UICorner", CastMarkerText).CornerRadius = UDim.new(0, 5)

local function updateCastMarker()
    if not castPosition then
        CastMarker.Visible = false
        return
    end

    local inset = GuiService:GetGuiInset()

    CastMarker.Position = UDim2.fromOffset(
        castPosition.X - inset.X,
        castPosition.Y - inset.Y
    )

    CastMarker.Visible = true
end

-- Players

label(
    PlayersTab,
    "Spectate Player",
    UDim2.fromOffset(0, 0),
    UDim2.new(1, 0, 0, 28)
).Font = Enum.Font.GothamBold

local PlayerList = Instance.new("ScrollingFrame")
PlayerList.Size = UDim2.new(1, 0, 0, 230)
PlayerList.Position = UDim2.fromOffset(0, 32)
PlayerList.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
PlayerList.BorderSizePixel = 0
PlayerList.ScrollBarThickness = 3
PlayerList.AutomaticCanvasSize = Enum.AutomaticSize.Y
PlayerList.CanvasSize = UDim2.new()
PlayerList.Parent = PlayersTab

Instance.new("UICorner", PlayerList).CornerRadius = UDim.new(0, 7)

local PlayerLayout = Instance.new("UIListLayout")
PlayerLayout.Padding = UDim.new(0, 3)
PlayerLayout.Parent = PlayerList

local PlayerPadding = Instance.new("UIPadding")
PlayerPadding.PaddingTop = UDim.new(0, 4)
PlayerPadding.PaddingLeft = UDim.new(0, 4)
PlayerPadding.PaddingRight = UDim.new(0, 4)
PlayerPadding.Parent = PlayerList

local StopSpectate = button(
    PlayersTab,
    "Stop Spectate",
    UDim2.fromOffset(0, 272),
    UDim2.new(1, 0, 0, 34)
)

local function stopSpectate()
    spectatingPlayer = nil

    local humanoid = getHumanoid(LocalPlayer)

    if humanoid then
        Camera.CameraType = Enum.CameraType.Custom
        Camera.CameraSubject = humanoid
    end
end

local function spectate(player)
    local humanoid = getHumanoid(player)

    if not humanoid then
        return
    end

    spectatingPlayer = player
    Camera.CameraType = Enum.CameraType.Custom
    Camera.CameraSubject = humanoid
end

local function refreshSpectateList()
    for _, v in ipairs(PlayerList:GetChildren()) do
        if v:IsA("TextButton") then
            v:Destroy()
        end
    end

    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer then
            local b = button(
                PlayerList,
                player.DisplayName .. " (@" .. player.Name .. ")",
                nil,
                UDim2.new(1, -8, 0, 29)
            )

            b.TextSize = 12

            b.MouseButton1Click:Connect(function()
                spectate(player)
            end)
        end
    end
end

StopSpectate.MouseButton1Click:Connect(stopSpectate)

-- VC Bypass

label(
    VCTab,
    "VC Bypass",
    UDim2.fromOffset(0, 0),
    UDim2.new(1, 0, 0, 35)
).Font = Enum.Font.GothamBold

label(
    VCTab,
    "Run Anti VC Ban script",
    UDim2.fromOffset(0, 40),
    UDim2.new(1, 0, 0, 25)
)

local RunVC = button(
    VCTab,
    "Run VC Bypass",
    UDim2.fromOffset(0, 75),
    UDim2.new(1, 0, 0, 40)
)

RunVC.MouseButton1Click:Connect(function()
    task.spawn(function()
        local ok = pcall(function()
            loadstring(game:HttpGet(
                "https://raw.githubusercontent.com/imshrak/anti-vcb/refs/heads/main/main"
            ))()
        end)

        RunVC.Text = ok and "VC Bypass Loaded" or "Failed"

        task.delay(2, function()
            if RunVC and RunVC.Parent then
                RunVC.Text = "Run VC Bypass"
            end
        end)
    end)
end)

-- Misc

local MiscScroll = Instance.new("ScrollingFrame")
MiscScroll.Size = UDim2.fromScale(1, 1)
MiscScroll.BackgroundTransparency = 1
MiscScroll.BorderSizePixel = 0
MiscScroll.ScrollBarThickness = 4
MiscScroll.CanvasSize = UDim2.fromOffset(0, 1080)
MiscScroll.Parent = MiscTab

label(
    MiscScroll,
    "Player ESP",
    UDim2.fromOffset(0, 0),
    UDim2.new(1, -8, 0, 26)
).Font = Enum.Font.GothamBold

local SelectedText = label(
    MiscScroll,
    "Selected: None",
    UDim2.fromOffset(0, 26),
    UDim2.new(1, -8, 0, 24)
)

SelectedText.TextSize = 12

local ESPPlayerList = Instance.new("ScrollingFrame")
ESPPlayerList.Size = UDim2.new(1, -8, 0, 88)
ESPPlayerList.Position = UDim2.fromOffset(0, 54)
ESPPlayerList.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
ESPPlayerList.BorderSizePixel = 0
ESPPlayerList.ScrollBarThickness = 3
ESPPlayerList.AutomaticCanvasSize = Enum.AutomaticSize.Y
ESPPlayerList.CanvasSize = UDim2.new()
ESPPlayerList.Parent = MiscScroll

Instance.new("UICorner", ESPPlayerList).CornerRadius = UDim.new(0, 7)

local ESPLayout = Instance.new("UIListLayout")
ESPLayout.Padding = UDim.new(0, 3)
ESPLayout.Parent = ESPPlayerList

local ESPPadding = Instance.new("UIPadding")
ESPPadding.PaddingTop = UDim.new(0, 4)
ESPPadding.PaddingLeft = UDim.new(0, 4)
ESPPadding.PaddingRight = UDim.new(0, 4)
ESPPadding.Parent = ESPPlayerList

local ESPToggle = button(
    MiscScroll,
    "Selected Charm ESP: OFF",
    UDim2.fromOffset(0, 150),
    UDim2.new(1, -8, 0, 36)
)

local NameToggle = button(
    MiscScroll,
    "Selected Name ESP: OFF",
    UDim2.fromOffset(0, 194),
    UDim2.new(1, -8, 0, 36)
)

local ESPAllToggle = button(
    MiscScroll,
    "ESP All: OFF",
    UDim2.fromOffset(0, 238),
    UDim2.new(1, -8, 0, 36)
)

local VoiceESPToggle = button(
    MiscScroll,
    "Voice ESP (Mic On): OFF",
    UDim2.fromOffset(0, 282),
    UDim2.new(1, -8, 0, 36)
)

local CameraTitle = label(
    MiscScroll,
    "Camera",
    UDim2.fromOffset(0, 334),
    UDim2.new(1, -8, 0, 28)
)
CameraTitle.Font = Enum.Font.GothamBold

local MaxZoomBox = textbox(
    MiscScroll,
    tostring(math.floor(LocalPlayer.CameraMaxZoomDistance)),
    UDim2.fromOffset(0, 369),
    UDim2.new(0.58, -4, 0, 36)
)

local ApplyZoom = button(
    MiscScroll,
    "Apply Max Zoom",
    UDim2.new(0.58, 4, 0, 369),
    UDim2.new(0.42, -12, 0, 36)
)

local CamNoclipToggle = button(
    MiscScroll,
    "Cam Noclip: OFF",
    UDim2.fromOffset(0, 413),
    UDim2.new(1, -8, 0, 36)
)

local ResetZoom = button(
    MiscScroll,
    "Reset Max Zoom",
    UDim2.fromOffset(0, 457),
    UDim2.new(1, -8, 0, 36)
)

local MovementTitle = label(
    MiscScroll,
    "Movement",
    UDim2.fromOffset(0, 509),
    UDim2.new(1, -8, 0, 28)
)
MovementTitle.Font = Enum.Font.GothamBold

local BypassNoclipToggle = button(
    MiscScroll,
    "Bypass Noclip: OFF",
    UDim2.fromOffset(0, 544),
    UDim2.new(1, -8, 0, 36)
)

local BypassInfjumpToggle = button(
    MiscScroll,
    "Bypass Infjump: OFF",
    UDim2.fromOffset(0, 588),
    UDim2.new(1, -8, 0, 36)
)

local JumpAirToggle = button(
    MiscScroll,
    "Fly: OFF",
    UDim2.fromOffset(0, 632),
    UDim2.new(1, -8, 0, 36)
)

local FlySpeedLabel = label(
    MiscScroll,
    "Fly Speed (1-500)",
    UDim2.fromOffset(0, 676),
    UDim2.new(1, -8, 0, 24)
)
FlySpeedLabel.TextSize = 12

local FlySpeedBar = Instance.new("Frame")
FlySpeedBar.Size = UDim2.new(0.68, -4, 0, 10)
FlySpeedBar.Position = UDim2.fromOffset(0, 710)
FlySpeedBar.BackgroundColor3 = Color3.fromRGB(45, 45, 54)
FlySpeedBar.BorderSizePixel = 0
FlySpeedBar.Parent = MiscScroll
Instance.new("UICorner", FlySpeedBar).CornerRadius = UDim.new(1, 0)

local FlySpeedFill = Instance.new("Frame")
FlySpeedFill.Size = UDim2.new((flySpeed - 1) / 499, 0, 1, 0)
FlySpeedFill.BackgroundColor3 = Color3.fromRGB(120, 120, 160)
FlySpeedFill.BorderSizePixel = 0
FlySpeedFill.Parent = FlySpeedBar
Instance.new("UICorner", FlySpeedFill).CornerRadius = UDim.new(1, 0)

local FlySpeedKnob = Instance.new("Frame")
FlySpeedKnob.Size = UDim2.fromOffset(16, 16)
FlySpeedKnob.AnchorPoint = Vector2.new(0.5, 0.5)
FlySpeedKnob.Position = UDim2.new((flySpeed - 1) / 499, 0, 0.5, 0)
FlySpeedKnob.BackgroundColor3 = Color3.fromRGB(235, 235, 245)
FlySpeedKnob.BorderSizePixel = 0
FlySpeedKnob.Parent = FlySpeedBar
Instance.new("UICorner", FlySpeedKnob).CornerRadius = UDim.new(1, 0)

local FlySpeedBox = textbox(
    MiscScroll,
    tostring(flySpeed),
    UDim2.new(0.70, 0, 0, 696),
    UDim2.new(0.30, -8, 0, 36)
)
FlySpeedBox.PlaceholderText = "1-500"

local ToolsTitle = label(
    MiscScroll,
    "Tools",
    UDim2.fromOffset(0, 752),
    UDim2.new(1, -8, 0, 28)
)
ToolsTitle.Font = Enum.Font.GothamBold

local BypassDarkDexButton = button(
    MiscScroll,
    "Bypass Dark Dex",
    UDim2.fromOffset(0, 787),
    UDim2.new(1, -8, 0, 38)
)

local EffectsTitle = label(
    MiscScroll,
    "Player Effects",
    UDim2.fromOffset(0, 842),
    UDim2.new(1, -8, 0, 28)
)
EffectsTitle.Font = Enum.Font.GothamBold

local RGBPlayerToggle = button(
    MiscScroll,
    "RGB Player: OFF",
    UDim2.fromOffset(0, 877),
    UDim2.new(1, -8, 0, 36)
)

local SpinToggle = button(
    MiscScroll,
    "Spin: OFF",
    UDim2.fromOffset(0, 921),
    UDim2.new(1, -8, 0, 36)
)

local SpinSpeedLabel = label(
    MiscScroll,
    "Spin Speed (1-500)",
    UDim2.fromOffset(0, 965),
    UDim2.new(1, -8, 0, 24)
)
SpinSpeedLabel.TextSize = 12

local SpinSpeedBar = Instance.new("Frame")
SpinSpeedBar.Size = UDim2.new(0.68, -4, 0, 10)
SpinSpeedBar.Position = UDim2.fromOffset(0, 999)
SpinSpeedBar.BackgroundColor3 = Color3.fromRGB(45, 45, 54)
SpinSpeedBar.BorderSizePixel = 0
SpinSpeedBar.Parent = MiscScroll
Instance.new("UICorner", SpinSpeedBar).CornerRadius = UDim.new(1, 0)

local SpinSpeedFill = Instance.new("Frame")
SpinSpeedFill.Size = UDim2.new((spinSpeed - 1) / 499, 0, 1, 0)
SpinSpeedFill.BackgroundColor3 = Color3.fromRGB(255, 80, 180)
SpinSpeedFill.BorderSizePixel = 0
SpinSpeedFill.Parent = SpinSpeedBar
Instance.new("UICorner", SpinSpeedFill).CornerRadius = UDim.new(1, 0)

local SpinSpeedKnob = Instance.new("Frame")
SpinSpeedKnob.Size = UDim2.fromOffset(16, 16)
SpinSpeedKnob.AnchorPoint = Vector2.new(0.5, 0.5)
SpinSpeedKnob.Position = UDim2.new((spinSpeed - 1) / 499, 0, 0.5, 0)
SpinSpeedKnob.BackgroundColor3 = Color3.fromRGB(245, 245, 250)
SpinSpeedKnob.BorderSizePixel = 0
SpinSpeedKnob.Parent = SpinSpeedBar
Instance.new("UICorner", SpinSpeedKnob).CornerRadius = UDim.new(1, 0)

local SpinSpeedBox = textbox(
    MiscScroll,
    tostring(spinSpeed),
    UDim2.new(0.70, 0, 0, 985),
    UDim2.new(0.30, -8, 0, 36)
)
SpinSpeedBox.PlaceholderText = "1-500"

local function removeESP(player)
    local data = espObjects[player]

    if data then
        for _, obj in pairs(data) do
            pcall(function()
                obj:Destroy()
            end)
        end
    end

    espObjects[player] = nil
end

local function clearVoiceESP()
    for _, data in pairs(voiceESPObjects) do
        for _, obj in pairs(data) do
            pcall(function()
                obj:Destroy()
            end)
        end
    end

    table.clear(voiceESPObjects)
end

local function playerMicIsOn(player)
    if not player or player == LocalPlayer then
        return false
    end

    local input = player:FindFirstChildWhichIsA("AudioDeviceInput", true)

    if not input then
        return false
    end

    local active = false
    local muted = true

    pcall(function()
        active = input.Active
    end)

    pcall(function()
        muted = input.Muted
    end)

    return active and not muted
end

local function updateVoiceESP()
    clearVoiceESP()

    if not voiceESPEnabled then
        return
    end

    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and playerMicIsOn(player) then
            local character = player.Character
            local head = character and character:FindFirstChild("Head")

            if character and head then
                local data = {}

                local highlight = Instance.new("Highlight")
                highlight.Name = "KEYEYS_VoiceESP"
                highlight.Adornee = character
                highlight.FillColor = Color3.fromRGB(80, 220, 150)
                highlight.FillTransparency = 0.55
                highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
                highlight.OutlineTransparency = 0
                highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
                highlight.Parent = Gui
                data.Highlight = highlight

                local billboard = Instance.new("BillboardGui")
                billboard.Name = "KEYEYS_VoiceName"
                billboard.Adornee = head
                billboard.Size = UDim2.fromOffset(220, 34)
                billboard.StudsOffset = Vector3.new(0, 2.8, 0)
                billboard.AlwaysOnTop = true
                billboard.Parent = Gui

                local text = Instance.new("TextLabel")
                text.Size = UDim2.fromScale(1, 1)
                text.BackgroundTransparency = 1
                text.Text = "MIC ON | " .. player.DisplayName
                text.TextColor3 = Color3.fromRGB(120, 255, 185)
                text.TextStrokeTransparency = 0
                text.TextSize = 13
                text.Font = Enum.Font.GothamBold
                text.Parent = billboard

                data.Billboard = billboard
                voiceESPObjects[player] = data
            end
        end
    end
end

local function createESP(player, charm, nameESP)
    removeESP(player)

    if not player or player == LocalPlayer then
        return
    end

    local character = player.Character

    if not character then
        return
    end

    if not charm and not nameESP then
        return
    end

    espObjects[player] = {}

    if charm then
        local highlight = Instance.new("Highlight")
        highlight.Name = "KEYEYS_Charm"
        highlight.FillColor = Color3.fromRGB(255, 60, 60)
        highlight.FillTransparency = 0.55
        highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
        highlight.OutlineTransparency = 0
        highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
        highlight.Adornee = character
        highlight.Parent = Gui

        espObjects[player].Highlight = highlight
    end

    if nameESP then
        local head = character:FindFirstChild("Head")

        if head then
            local billboard = Instance.new("BillboardGui")
            billboard.Name = "KEYEYS_Name"
            billboard.Adornee = head
            billboard.Size = UDim2.fromOffset(220, 35)
            billboard.StudsOffset = Vector3.new(0, 2.5, 0)
            billboard.AlwaysOnTop = true
            billboard.Parent = Gui

            local text = Instance.new("TextLabel")
            text.Size = UDim2.fromScale(1, 1)
            text.BackgroundTransparency = 1
            text.Text =
                player.DisplayName ..
                " [@" ..
                player.Name ..
                "]"
            text.TextColor3 = Color3.new(1, 1, 1)
            text.TextStrokeTransparency = 0
            text.TextSize = 14
            text.Font = Enum.Font.GothamBold
            text.Parent = billboard

            espObjects[player].Billboard = billboard
        end
    end
end

local function refreshESP()
    for player in pairs(espObjects) do
        removeESP(player)
    end

    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer then
            local charm =
                espAllEnabled
                or (
                    player == selectedPlayer
                    and espEnabled
                )

            local nameESP =
                espAllEnabled
                or (
                    player == selectedPlayer
                    and nameEnabled
                )

            if charm or nameESP then
                createESP(player, charm, nameESP)
            end
        end
    end
end

local function refreshESPList()
    for _, v in ipairs(ESPPlayerList:GetChildren()) do
        if v:IsA("TextButton") then
            v:Destroy()
        end
    end

    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer then
            local b = button(
                ESPPlayerList,
                player.DisplayName .. " (@" .. player.Name .. ")",
                nil,
                UDim2.new(1, -8, 0, 27)
            )

            b.TextSize = 11

            b.MouseButton1Click:Connect(function()
                selectedPlayer = player

                SelectedText.Text =
                    "Selected: "
                    .. player.DisplayName
                    .. " (@"
                    .. player.Name
                    .. ")"

                refreshESP()
            end)
        end
    end
end

ESPToggle.MouseButton1Click:Connect(function()
    espEnabled = not espEnabled

    ESPToggle.Text =
        "Selected Charm ESP: "
        .. (espEnabled and "ON" or "OFF")

    refreshESP()
end)

NameToggle.MouseButton1Click:Connect(function()
    nameEnabled = not nameEnabled

    NameToggle.Text =
        "Selected Name ESP: "
        .. (nameEnabled and "ON" or "OFF")

    refreshESP()
end)

ESPAllToggle.MouseButton1Click:Connect(function()
    espAllEnabled = not espAllEnabled

    ESPAllToggle.Text =
        "ESP All: "
        .. (espAllEnabled and "ON" or "OFF")

    refreshESP()
end)

VoiceESPToggle.MouseButton1Click:Connect(function()
    voiceESPEnabled = not voiceESPEnabled

    VoiceESPToggle.Text =
        "Voice ESP (Mic On): "
        .. (voiceESPEnabled and "ON" or "OFF")

    updateVoiceESP()
end)

local function applyMaxZoom()
    local value = tonumber(MaxZoomBox.Text)

    if not value then
        return
    end

    value = math.clamp(value, 0.5, 100000)

    LocalPlayer.CameraMaxZoomDistance = value
    MaxZoomBox.Text = tostring(value)
end

ApplyZoom.MouseButton1Click:Connect(applyMaxZoom)

MaxZoomBox.FocusLost:Connect(function(enterPressed)
    if enterPressed then
        applyMaxZoom()
    end
end)

ResetZoom.MouseButton1Click:Connect(function()
    LocalPlayer.CameraMaxZoomDistance = originalMaxZoom
    MaxZoomBox.Text = tostring(originalMaxZoom)
end)

CamNoclipToggle.MouseButton1Click:Connect(function()
    camNoclipEnabled = not camNoclipEnabled

    pcall(function()
        LocalPlayer.DevCameraOcclusionMode =
            camNoclipEnabled
            and Enum.DevCameraOcclusionMode.Invisicam
            or originalOcclusion
    end)

    CamNoclipToggle.Text =
        "Cam Noclip: "
        .. (camNoclipEnabled and "ON" or "OFF")
end)

local function setBypassNoclip(state)
    bypassNoclipEnabled = state

    if not state then
        for part, oldState in pairs(noclipParts) do
            if part and part.Parent then
                pcall(function()
                    part.CanCollide = oldState
                end)
            end
        end

        table.clear(noclipParts)
    end

    BypassNoclipToggle.Text =
        "Bypass Noclip: "
        .. (state and "ON" or "OFF")
end

local function setBypassInfjump(state)
    bypassInfjumpEnabled = state

    BypassInfjumpToggle.Text =
        "Bypass Infjump: "
        .. (state and "ON" or "OFF")
end

BypassNoclipToggle.MouseButton1Click:Connect(function()
    setBypassNoclip(not bypassNoclipEnabled)
end)

BypassInfjumpToggle.MouseButton1Click:Connect(function()
    setBypassInfjump(not bypassInfjumpEnabled)
end)

local function setJumpAir(state)
    jumpAirEnabled = state

    local character = getCharacter()
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    local root = character and character:FindFirstChild("HumanoidRootPart")

    if state then
        if root then
            -- Hold the exact current height. No +HipHeight / jump boost.
            jumpAirHoverY = root.Position.Y
            root.AssemblyLinearVelocity = Vector3.new(
                root.AssemblyLinearVelocity.X,
                0,
                root.AssemblyLinearVelocity.Z
            )
        end

        if humanoid then
            pcall(function()
                if jumpAirOriginalJumpEnabled == nil then
                    jumpAirOriginalJumpEnabled = humanoid:GetStateEnabled(
                        Enum.HumanoidStateType.Jumping
                    )
                end

                humanoid.Jump = false
                humanoid:SetStateEnabled(
                    Enum.HumanoidStateType.Jumping,
                    false
                )
            end)
        end
    else
        jumpAirHoverY = nil

        if humanoid then
            pcall(function()
                humanoid:SetStateEnabled(
                    Enum.HumanoidStateType.Jumping,
                    jumpAirOriginalJumpEnabled ~= false
                )
            end)
        end

        jumpAirOriginalJumpEnabled = nil
    end

    JumpAirToggle.Text =
        "Fly: "
        .. (state and "ON" or "OFF")
end

local flySpeedDragging = false

local function setFlySpeed(value)
    value = tonumber(value) or flySpeed
    value = math.clamp(math.floor(value + 0.5), 1, 500)
    flySpeed = value
    FlySpeedBox.Text = tostring(value)

    local alpha = (value - 1) / 499
    FlySpeedFill.Size = UDim2.new(alpha, 0, 1, 0)
    FlySpeedKnob.Position = UDim2.new(alpha, 0, 0.5, 0)
end

local function setFlySpeedFromX(x)
    local width = FlySpeedBar.AbsoluteSize.X
    if width <= 0 then return end
    local alpha = math.clamp((x - FlySpeedBar.AbsolutePosition.X) / width, 0, 1)
    setFlySpeed(1 + alpha * 499)
end

FlySpeedBar.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
        flySpeedDragging = true
        setFlySpeedFromX(input.Position.X)
    end
end)

FlySpeedKnob.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
        flySpeedDragging = true
        setFlySpeedFromX(input.Position.X)
    end
end)

connect(UIS.InputChanged, function(input)
    if not flySpeedDragging then return end
    if input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch then
        setFlySpeedFromX(input.Position.X)
    end
end)

connect(UIS.InputEnded, function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
        flySpeedDragging = false
    end
end)

FlySpeedBox.FocusLost:Connect(function()
    setFlySpeed(FlySpeedBox.Text)
end)

JumpAirToggle.MouseButton1Click:Connect(function()
    setJumpAir(not jumpAirEnabled)
end)

local function restoreRGBPlayer()
    for part, color in pairs(rgbOriginalColors) do
        if part and part.Parent then
            pcall(function()
                part.Color = color
            end)
        end
    end
    table.clear(rgbOriginalColors)
end

local function setRGBPlayer(state)
    rgbPlayerEnabled = state
    if not state then
        restoreRGBPlayer()
    end
    RGBPlayerToggle.Text = "RGB Player: " .. (state and "ON" or "OFF")
end

local function setSpin(state)
    spinEnabled = state
    local character = getCharacter()
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    if state then
        if humanoid then
            if spinOriginalAutoRotate == nil then
                spinOriginalAutoRotate = humanoid.AutoRotate
            end
            humanoid.AutoRotate = false
        end
    else
        if humanoid then
            humanoid.AutoRotate = spinOriginalAutoRotate == nil and true or spinOriginalAutoRotate
        end
        spinOriginalAutoRotate = nil
    end
    SpinToggle.Text = "Spin: " .. (state and "ON" or "OFF")
end

local spinSpeedDragging = false

local function setSpinSpeed(value)
    value = tonumber(value) or spinSpeed
    value = math.clamp(math.floor(value + 0.5), 1, 500)
    spinSpeed = value
    SpinSpeedBox.Text = tostring(value)
    local alpha = (value - 1) / 499
    SpinSpeedFill.Size = UDim2.new(alpha, 0, 1, 0)
    SpinSpeedKnob.Position = UDim2.new(alpha, 0, 0.5, 0)
end

local function setSpinSpeedFromX(x)
    local width = SpinSpeedBar.AbsoluteSize.X
    if width <= 0 then return end
    local alpha = math.clamp((x - SpinSpeedBar.AbsolutePosition.X) / width, 0, 1)
    setSpinSpeed(1 + alpha * 499)
end

RGBPlayerToggle.MouseButton1Click:Connect(function()
    setRGBPlayer(not rgbPlayerEnabled)
end)

SpinToggle.MouseButton1Click:Connect(function()
    setSpin(not spinEnabled)
end)

SpinSpeedBar.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
        spinSpeedDragging = true
        setSpinSpeedFromX(input.Position.X)
    end
end)

SpinSpeedKnob.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
        spinSpeedDragging = true
        setSpinSpeedFromX(input.Position.X)
    end
end)

connect(UIS.InputChanged, function(input)
    if not spinSpeedDragging then return end
    if input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch then
        setSpinSpeedFromX(input.Position.X)
    end
end)

connect(UIS.InputEnded, function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
        spinSpeedDragging = false
    end
end)

SpinSpeedBox.FocusLost:Connect(function()
    setSpinSpeed(SpinSpeedBox.Text)
end)

BypassDarkDexButton.MouseButton1Click:Connect(function()
    task.spawn(function()
        BypassDarkDexButton.Text = "Loading..."

        local ok = pcall(function()
            loadstring(game:HttpGet(
                "https://pastefy.app/UJng3qj3/raw"
            ))()
        end)

        BypassDarkDexButton.Text =
            ok and "Dark Dex Loaded" or "Load Failed"

        task.delay(2, function()
            if BypassDarkDexButton
                and BypassDarkDexButton.Parent then

                BypassDarkDexButton.Text = "Bypass Dark Dex"
            end
        end)
    end)
end)

connect(RunService.Stepped, function()
    if not bypassNoclipEnabled then
        return
    end

    local character = getCharacter()

    if not character then
        return
    end

    for _, obj in ipairs(character:GetDescendants()) do
        if obj:IsA("BasePart") and obj.CanCollide then
            if noclipParts[obj] == nil then
                noclipParts[obj] = obj.CanCollide
            end

            obj.CanCollide = false
        end
    end
end)

connect(UIS.JumpRequest, function()
    if not bypassInfjumpEnabled then
        return
    end

    local character = getCharacter()

    local humanoid =
        character
        and character:FindFirstChildOfClass("Humanoid")

    if humanoid then
        humanoid:ChangeState(
            Enum.HumanoidStateType.Jumping
        )
    end
end)

-- Fishing

local FishingScroll = Instance.new("ScrollingFrame")
FishingScroll.Size = UDim2.fromScale(1, 1)
FishingScroll.BackgroundTransparency = 1
FishingScroll.BorderSizePixel = 0
FishingScroll.ScrollBarThickness = 4
FishingScroll.CanvasSize = UDim2.fromOffset(0, 790)
FishingScroll.Parent = FishingTab

local FishTitle = label(
    FishingScroll,
    "Auto Fishing",
    UDim2.fromOffset(0, 0),
    UDim2.new(1, -8, 0, 26)
)
FishTitle.Font = Enum.Font.GothamBold

local CastPositionText = label(
    FishingScroll,
    "Cast Position: Not Set",
    UDim2.fromOffset(0, 28),
    UDim2.new(1, -8, 0, 25)
)
CastPositionText.TextSize = 12

local SetCastPosition = button(
    FishingScroll,
    "Set Cast Mouse Position",
    UDim2.fromOffset(0, 58),
    UDim2.new(1, -8, 0, 38)
)

local AutoFishToggle = button(
    FishingScroll,
    "Auto Fish: OFF",
    UDim2.fromOffset(0, 104),
    UDim2.new(1, -8, 0, 38)
)

local AutoFishBind = button(
    FishingScroll,
    "Auto Fish Key: F6",
    UDim2.fromOffset(0, 150),
    UDim2.new(1, -8, 0, 34)
)

bindButtons.AutoFish = AutoFishBind

local ControlTitle = label(
    FishingScroll,
    "Player / Camera Lock",
    UDim2.fromOffset(0, 200),
    UDim2.new(1, -8, 0, 28)
)
ControlTitle.Font = Enum.Font.GothamBold

local AnchorToggle = button(
    FishingScroll,
    "Anchor Player: OFF",
    UDim2.fromOffset(0, 233),
    UDim2.new(0.62, -4, 0, 35)
)

local AnchorBind = button(
    FishingScroll,
    "F8",
    UDim2.new(0.62, 4, 0, 233),
    UDim2.new(0.38, -12, 0, 35)
)

bindButtons.Anchor = AnchorBind

local LockMouseToggle = button(
    FishingScroll,
    "Lock Mouse: OFF",
    UDim2.fromOffset(0, 276),
    UDim2.new(0.62, -4, 0, 35)
)

local LockMouseBind = button(
    FishingScroll,
    "F9",
    UDim2.new(0.62, 4, 0, 276),
    UDim2.new(0.38, -12, 0, 35)
)

bindButtons.LockMouse = LockMouseBind

local LockScreenToggle = button(
    FishingScroll,
    "Lock Screen: OFF",
    UDim2.fromOffset(0, 319),
    UDim2.new(0.62, -4, 0, 35)
)

local LockScreenBind = button(
    FishingScroll,
    "F10",
    UDim2.new(0.62, 4, 0, 319),
    UDim2.new(0.38, -12, 0, 35)
)

bindButtons.LockScreen = LockScreenBind

local FloatTitle = label(
    FishingScroll,
    "Float Teleport",
    UDim2.fromOffset(0, 372),
    UDim2.new(1, -8, 0, 28)
)
FloatTitle.Font = Enum.Font.GothamBold

local TPHitboxToggle = button(
    FishingScroll,
    "[ ] TP Float Hitbox",
    UDim2.fromOffset(0, 407),
    UDim2.new(1, -8, 0, 36)
)

local TPFloatToggle = button(
    FishingScroll,
    "[X] TP Float",
    UDim2.fromOffset(0, 451),
    UDim2.new(1, -8, 0, 36)
)

label(
    FishingScroll,
    "X",
    UDim2.fromOffset(0, 497),
    UDim2.fromOffset(20, 34)
)

local FloatX = textbox(
    FishingScroll,
    tostring(floatTarget.X),
    UDim2.fromOffset(22, 497),
    UDim2.fromOffset(230, 34)
)

label(
    FishingScroll,
    "Y",
    UDim2.fromOffset(0, 539),
    UDim2.fromOffset(20, 34)
)

local FloatY = textbox(
    FishingScroll,
    tostring(floatTarget.Y),
    UDim2.fromOffset(22, 539),
    UDim2.fromOffset(230, 34)
)

label(
    FishingScroll,
    "Z",
    UDim2.fromOffset(0, 581),
    UDim2.fromOffset(20, 34)
)

local FloatZ = textbox(
    FishingScroll,
    tostring(floatTarget.Z),
    UDim2.fromOffset(22, 581),
    UDim2.fromOffset(230, 34)
)

local SetFloatXYZ = button(
    FishingScroll,
    "Set Float XYZ",
    UDim2.fromOffset(0, 625),
    UDim2.new(1, -8, 0, 36)
)

local FloatLoopToggle = button(
    FishingScroll,
    "Float TP Loop: OFF",
    UDim2.fromOffset(0, 669),
    UDim2.new(0.62, -4, 0, 36)
)

local FloatLoopBind = button(
    FishingScroll,
    "F7",
    UDim2.new(0.62, 4, 0, 669),
    UDim2.new(0.38, -12, 0, 36)
)

bindButtons.FloatLoop = FloatLoopBind

local FloatStatus = label(
    FishingScroll,
    "Float: Waiting",
    UDim2.fromOffset(0, 713),
    UDim2.new(1, -8, 0, 28)
)

FloatStatus.TextSize = 12

local function findRod()
    local character = getCharacter()

    if character then
        local equipped = character:FindFirstChild("FishingRod")

        if equipped then
            return equipped
        end
    end

    local backpack = LocalPlayer:FindFirstChildOfClass("Backpack")

    if backpack then
        return backpack:FindFirstChild("FishingRod")
    end
end

local function equipRod()
    local character = getCharacter()

    if not character then
        return
    end

    local equipped = character:FindFirstChild("FishingRod")

    if equipped then
        return equipped
    end

    local backpack = LocalPlayer:FindFirstChildOfClass("Backpack")

    if not backpack then
        return
    end

    local rod = backpack:FindFirstChild("FishingRod")

    if rod and rod:IsA("Tool") then
        local humanoid =
            character:FindFirstChildOfClass("Humanoid")

        if humanoid then
            humanoid:EquipTool(rod)
            task.wait(0.15)
        end
    end

    return character:FindFirstChild("FishingRod")
end

local function unequipRod()
    local character = getCharacter()

    if not character then
        return
    end

    local humanoid =
        character:FindFirstChildOfClass("Humanoid")

    if humanoid then
        humanoid:UnequipTools()
    end
end

local function getFishingRod()
    local character = getCharacter()

    if not character then
        return
    end

    return character:FindFirstChild("FishingRod")
end

local function getFloatHitbox()
    local rod = getFishingRod()

    if not rod then
        return
    end

    return rod:FindFirstChild("Float Hitbox")
end

local function getFloat()
    local hitbox = getFloatHitbox()

    if not hitbox then
        return
    end

    return hitbox:FindFirstChild("Float")
end

local function clearFloatESP()
    for _, object in pairs(floatESPObjects) do
        pcall(function()
            object:Destroy()
        end)
    end

    table.clear(floatESPObjects)
end

local lastESPFloat
local lastESPHitbox

local function updateFloatESP()
    if not autoFishEnabled then
        if next(floatESPObjects) then
            clearFloatESP()
        end

        lastESPFloat = nil
        lastESPHitbox = nil
        return
    end

    local hitbox = getFloatHitbox()
    local float = getFloat()

    if hitbox == lastESPHitbox
        and float == lastESPFloat
        and next(floatESPObjects) then
        return
    end

    clearFloatESP()

    lastESPHitbox = hitbox
    lastESPFloat = float

    if hitbox
        and (
            hitbox:IsA("BasePart")
            or hitbox:IsA("Model")
        ) then

        local highlight = Instance.new("Highlight")
        highlight.Name = "KEYEYS_FloatHitboxESP"
        highlight.Adornee = hitbox
        highlight.FillColor = Color3.fromRGB(0, 200, 255)
        highlight.FillTransparency = 0.7
        highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
        highlight.OutlineTransparency = 0
        highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
        highlight.Parent = Gui

        floatESPObjects.Hitbox = highlight
    end

    if float
        and (
            float:IsA("BasePart")
            or float:IsA("Model")
        ) then

        local highlight = Instance.new("Highlight")
        highlight.Name = "KEYEYS_FloatESP"
        highlight.Adornee = float
        highlight.FillColor = Color3.fromRGB(255, 215, 70)
        highlight.FillTransparency = 0.35
        highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
        highlight.OutlineTransparency = 0
        highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
        highlight.Parent = Gui

        floatESPObjects.Float = highlight
    end

    if float and float:IsA("BasePart") then
        local billboard = Instance.new("BillboardGui")
        billboard.Name = "KEYEYS_FloatName"
        billboard.Adornee = float
        billboard.Size = UDim2.fromOffset(120, 28)
        billboard.StudsOffset = Vector3.new(0, 1.5, 0)
        billboard.AlwaysOnTop = true
        billboard.Parent = Gui

        local text = Instance.new("TextLabel")
        text.Size = UDim2.fromScale(1, 1)
        text.BackgroundTransparency = 1
        text.Text = "FISH FLOAT"
        text.TextColor3 = Color3.fromRGB(255, 255, 255)
        text.TextStrokeTransparency = 0
        text.TextSize = 12
        text.Font = Enum.Font.GothamBold
        text.Parent = billboard

        floatESPObjects.Label = billboard
    end
end

local function notifyNoRod()
    if noRodNotified then
        return
    end

    noRodNotified = true

    pcall(function()
        StarterGui:SetCore("SendNotification", {
            Title = "Auto Fish",
            Text = "FishingRod not found. Please obtain a FishingRod first.",
            Duration = 6
        })
    end)
end

local function clickCastPosition()
    if not castPosition then
        return
    end

    VIM:SendMouseButtonEvent(
        castPosition.X,
        castPosition.Y,
        0,
        true,
        game,
        0
    )

    task.wait(0.05)

    VIM:SendMouseButtonEvent(
        castPosition.X,
        castPosition.Y,
        0,
        false,
        game,
        0
    )
end

local function zeroVelocity(obj)
    if obj and obj:IsA("BasePart") then
        obj.AssemblyLinearVelocity = Vector3.zero
        obj.AssemblyAngularVelocity = Vector3.zero
    end
end

local function moveObject(obj, position)
    if not obj then
        return false
    end

    local success = false

    pcall(function()
        if obj:IsA("BasePart") then
            obj.CFrame = CFrame.new(position)
            zeroVelocity(obj)
            success = true

        elseif obj:IsA("Model") then
            obj:PivotTo(CFrame.new(position))

            for _, part in ipairs(obj:GetDescendants()) do
                if part:IsA("BasePart") then
                    zeroVelocity(part)
                end
            end

            success = true

        elseif obj:IsA("Attachment") then
            local parent = obj.Parent

            if parent and parent:IsA("BasePart") then
                parent.CFrame = CFrame.new(position)
                zeroVelocity(parent)
                success = true
            end

        elseif obj:IsA("Folder") then
            local pivotPart =
                obj:FindFirstChildWhichIsA(
                    "BasePart",
                    true
                )

            if pivotPart then
                local delta =
                    CFrame.new(position)
                    * pivotPart.CFrame:Inverse()

                for _, part in ipairs(obj:GetDescendants()) do
                    if part:IsA("BasePart") then
                        part.CFrame = delta * part.CFrame
                        zeroVelocity(part)
                    end
                end

                success = true
            end
        end
    end)

    return success
end

local function moveFloatTargets()
    local hitbox = getFloatHitbox()

    if not hitbox then
        return false
    end

    local moved = false

    if tpHitboxEnabled then
        if moveObject(hitbox, floatTarget) then
            moved = true
        end
    end

    if tpFloatEnabled then
        local float = hitbox:FindFirstChild("Float")

        if float and moveObject(float, floatTarget) then
            moved = true
        end
    end

    return moved
end

local function setAnchor(state)
    anchorEnabled = state

    local character = getCharacter()
    local root =
        character
        and character:FindFirstChild("HumanoidRootPart")

    if root then
        root.Anchored = state
    end

    AnchorToggle.Text =
        "Anchor Player: "
        .. (state and "ON" or "OFF")
end

local function setLockMouse(state)
    lockMouseEnabled = state

    if not state then
        UIS.MouseBehavior = Enum.MouseBehavior.Default
    end

    LockMouseToggle.Text =
        "Lock Mouse: "
        .. (state and "ON" or "OFF")
end

local function setLockScreen(state)
    lockScreenEnabled = state

    if state then
        lockedCameraCFrame = Camera.CFrame
    else
        lockedCameraCFrame = nil
    end

    LockScreenToggle.Text =
        "Lock Screen: "
        .. (state and "ON" or "OFF")
end

local function setAutoFish(state)
    autoFishEnabled = state

    lastCast = 0
    rodNoFloatSince = nil
    noRodNotified = false

    if not state then
        clearFloatESP()
        lastESPFloat = nil
        lastESPHitbox = nil
    end

    AutoFishToggle.Text =
        "Auto Fish: "
        .. (state and "ON" or "OFF")
end

local function setFloatLoop(state)
    floatLoopEnabled = state

    FloatLoopToggle.Text =
        "Float TP Loop: "
        .. (state and "ON" or "OFF")
end

TPHitboxToggle.MouseButton1Click:Connect(function()
    tpHitboxEnabled = not tpHitboxEnabled

    TPHitboxToggle.Text =
        (tpHitboxEnabled and "[X] " or "[ ] ")
        .. "TP Float Hitbox"
end)

TPFloatToggle.MouseButton1Click:Connect(function()
    tpFloatEnabled = not tpFloatEnabled

    TPFloatToggle.Text =
        (tpFloatEnabled and "[X] " or "[ ] ")
        .. "TP Float"
end)

SetCastPosition.MouseButton1Click:Connect(function()
    selectingCastPosition = true
    SetCastPosition.Text = "Click fishing spot..."
end)

AutoFishToggle.MouseButton1Click:Connect(function()
    setAutoFish(not autoFishEnabled)
end)

AnchorToggle.MouseButton1Click:Connect(function()
    setAnchor(not anchorEnabled)
end)

LockMouseToggle.MouseButton1Click:Connect(function()
    setLockMouse(not lockMouseEnabled)
end)

LockScreenToggle.MouseButton1Click:Connect(function()
    setLockScreen(not lockScreenEnabled)
end)

FloatLoopToggle.MouseButton1Click:Connect(function()
    setFloatLoop(not floatLoopEnabled)
end)

SetFloatXYZ.MouseButton1Click:Connect(function()
    local x = tonumber(FloatX.Text)
    local y = tonumber(FloatY.Text)
    local z = tonumber(FloatZ.Text)

    if x and y and z then
        floatTarget = Vector3.new(x, y, z)

        SetFloatXYZ.Text = "XYZ Saved"

        task.delay(1, function()
            if SetFloatXYZ and SetFloatXYZ.Parent then
                SetFloatXYZ.Text = "Set Float XYZ"
            end
        end)
    else
        SetFloatXYZ.Text = "Invalid XYZ"

        task.delay(1, function()
            if SetFloatXYZ and SetFloatXYZ.Parent then
                SetFloatXYZ.Text = "Set Float XYZ"
            end
        end)
    end
end)

local function startBinding(name)
    bindingTarget = name

    local b = bindButtons[name]

    if b then
        b.Text = "Press Key..."
    end
end

AutoFishBind.MouseButton1Click:Connect(function()
    startBinding("AutoFish")
end)

FloatLoopBind.MouseButton1Click:Connect(function()
    startBinding("FloatLoop")
end)

AnchorBind.MouseButton1Click:Connect(function()
    startBinding("Anchor")
end)

LockMouseBind.MouseButton1Click:Connect(function()
    startBinding("LockMouse")
end)

LockScreenBind.MouseButton1Click:Connect(function()
    startBinding("LockScreen")
end)

connect(UIS.InputBegan, function(input, processed)
    if selectingCastPosition
        and input.UserInputType
            == Enum.UserInputType.MouseButton1 then

        local pos = UIS:GetMouseLocation()

        castPosition = Vector2.new(
            math.floor(pos.X),
            math.floor(pos.Y)
        )

        selectingCastPosition = false

        CastPositionText.Text =
            "Cast Position: X "
            .. math.floor(pos.X)
            .. " / Y "
            .. math.floor(pos.Y)

        SetCastPosition.Text = "Set Cast Mouse Position"

        updateCastMarker()

        return
    end

    if bindingTarget
        and input.UserInputType
            == Enum.UserInputType.Keyboard then

        local target = bindingTarget
        bindingTarget = nil

        keybinds[target] = input.KeyCode

        local b = bindButtons[target]

        if b then
            if target == "AutoFish" then
                b.Text =
                    "Auto Fish Key: "
                    .. input.KeyCode.Name
            else
                b.Text = input.KeyCode.Name
            end
        end

        return
    end

    if processed then
        return
    end

    if UIS:GetFocusedTextBox() then
        return
    end

    if input.KeyCode == keybinds.AutoFish then
        setAutoFish(not autoFishEnabled)

    elseif input.KeyCode == keybinds.FloatLoop then
        setFloatLoop(not floatLoopEnabled)

    elseif input.KeyCode == keybinds.Anchor then
        setAnchor(not anchorEnabled)

    elseif input.KeyCode == keybinds.LockMouse then
        setLockMouse(not lockMouseEnabled)

    elseif input.KeyCode == keybinds.LockScreen then
        setLockScreen(not lockScreenEnabled)
    end
end)

-- Auto Fish

task.spawn(function()
    while not closed do
        if autoFishEnabled and castPosition then
            local character = getCharacter()
            local anyRod = findRod()

            if not anyRod then
                FloatStatus.Text = "Float: FishingRod Missing"

                rodNoFloatSince = nil
                lastCast = 0

                notifyNoRod()

                updateFloatESP()

                task.wait(0.5)
                continue
            end

            noRodNotified = false

            local rod =
                character
                and character:FindFirstChild("FishingRod")

            local hitbox = getFloatHitbox()

            updateFloatESP()

            if hitbox then
                FloatStatus.Text = "Float: Active"

                rodNoFloatSince = nil

            else
                if not rod then
                    FloatStatus.Text =
                        "Float: Equipping Rod..."

                    rodNoFloatSince = nil
                    rod = equipRod()

                    if rod then
                        lastCast = 0
                    end
                end

                if rod then
                    if not rodNoFloatSince then
                        rodNoFloatSince = os.clock()
                    end

                    local noFloatTime =
                        os.clock() - rodNoFloatSince

                    if noFloatTime >= ROD_STUCK_TIMEOUT then
                        FloatStatus.Text =
                            "Float: Re-equipping Rod..."

                        unequipRod()

                        task.wait(0.35)

                        rod = equipRod()

                        task.wait(0.35)

                        rodNoFloatSince = os.clock()
                        lastCast = 0

                    else
                        FloatStatus.Text =
                            "Float: Casting... "
                            .. math.floor(noFloatTime)
                            .. "/10s"
                    end

                    if rod
                        and not getFloatHitbox()
                        and os.clock() - lastCast
                            >= CAST_DELAY then

                        clickCastPosition()
                        lastCast = os.clock()
                    end
                end
            end

        elseif autoFishEnabled then
            FloatStatus.Text =
                "Float: Set Cast Position"

            rodNoFloatSince = nil

            updateFloatESP()

        else
            rodNoFloatSince = nil

            FloatStatus.Text =
                getFloatHitbox()
                and "Float: Active"
                or "Float: Waiting"

            updateFloatESP()
        end

        task.wait(0.1)
    end
end)

-- Float TP Loop

task.spawn(function()
    while not closed do
        if floatLoopEnabled then
            if not tpHitboxEnabled
                and not tpFloatEnabled then

                FloatStatus.Text =
                    "Float: Select TP Target"
            else
                moveFloatTargets()
            end
        end

        task.wait(0.08)
    end
end)

-- Voice ESP

task.spawn(function()
    while not closed do
        if voiceESPEnabled then
            updateVoiceESP()
        elseif next(voiceESPObjects) then
            clearVoiceESP()
        end

        task.wait(0.4)
    end
end)

-- Fly
-- Space = up, LeftControl/LeftShift = down, WASD = horizontal.
-- Fly speed is adjustable from 1-500.

connect(RunService.Heartbeat, function(dt)
    if not jumpAirEnabled then
        return
    end

    local character = getCharacter()
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    local root = character and character:FindFirstChild("HumanoidRootPart")

    if not humanoid or not root or humanoid.Health <= 0 then
        return
    end

    if not jumpAirHoverY then
        jumpAirHoverY = root.Position.Y
    end

    -- Stop Roblox's normal jump impulse while Fly owns vertical movement.
    humanoid.Jump = false

    local cameraCF = Camera.CFrame
    local look = Vector3.new(cameraCF.LookVector.X, 0, cameraCF.LookVector.Z)
    local right = Vector3.new(cameraCF.RightVector.X, 0, cameraCF.RightVector.Z)

    if look.Magnitude > 0 then
        look = look.Unit
    end

    if right.Magnitude > 0 then
        right = right.Unit
    end

    local move = Vector3.zero

    if UIS:IsKeyDown(Enum.KeyCode.W) then move += look end
    if UIS:IsKeyDown(Enum.KeyCode.S) then move -= look end
    if UIS:IsKeyDown(Enum.KeyCode.D) then move += right end
    if UIS:IsKeyDown(Enum.KeyCode.A) then move -= right end

    if move.Magnitude > 1 then
        move = move.Unit
    end

    local verticalSpeed = flySpeed

    if UIS:IsKeyDown(Enum.KeyCode.Space) then
        jumpAirHoverY += verticalSpeed * dt
    end

    if UIS:IsKeyDown(Enum.KeyCode.LeftControl)
        or UIS:IsKeyDown(Enum.KeyCode.LeftShift) then

        jumpAirHoverY -= verticalSpeed * dt
    end

    local horizontalSpeed = flySpeed
    local current = root.AssemblyLinearVelocity
    local x = current.X * 0.15
    local z = current.Z * 0.15

    if move.Magnitude > 0 then
        x = move.X * horizontalSpeed
        z = move.Z * horizontalSpeed
    end

    -- Zero vertical velocity so there is no normal high jump.
    root.AssemblyLinearVelocity = Vector3.new(x, 0, z)

    -- Keep the body at the selected height exactly; only Space/Ctrl changes it.
    local pos = root.Position
    local rotation = root.CFrame.Rotation

    if math.abs(pos.Y - jumpAirHoverY) > 0.01 then
        root.CFrame = CFrame.new(
            pos.X,
            jumpAirHoverY,
            pos.Z
        ) * rotation
    end
end)

-- RGB Player / Spin

connect(RunService.Heartbeat, function(dt)
    local character = getCharacter()
    if rgbPlayerEnabled and character then
        local hue = (os.clock() * 0.22) % 1
        local color = Color3.fromHSV(hue, 1, 1)
        for _, obj in ipairs(character:GetDescendants()) do
            if obj:IsA("BasePart") and obj.Name ~= "HumanoidRootPart" then
                if rgbOriginalColors[obj] == nil then
                    rgbOriginalColors[obj] = obj.Color
                end
                obj.Color = color
            end
        end
    end

    if spinEnabled and character then
        local humanoid = character:FindFirstChildOfClass("Humanoid")
        local root = character:FindFirstChild("HumanoidRootPart")
        if humanoid and root and humanoid.Health > 0 then
            humanoid.AutoRotate = false
            root.AssemblyAngularVelocity = Vector3.zero
            root.CFrame = root.CFrame * CFrame.Angles(0, math.rad(spinSpeed) * dt, 0)
        end
    end
end)

-- Camera / Mouse Lock

connect(RunService.RenderStepped, function()
    if selectingCastPosition then
        UIS.MouseBehavior = Enum.MouseBehavior.Default

    elseif lockMouseEnabled then
        UIS.MouseBehavior =
            Enum.MouseBehavior.LockCurrentPosition
    end

    if lockScreenEnabled
        and lockedCameraCFrame then

        Camera.CFrame = lockedCameraCFrame
    end
end)

-- FE Scripts

label(
    FEScriptsTab,
    "FE Scripts",
    UDim2.fromOffset(0, 0),
    UDim2.new(1, 0, 0, 35)
).Font = Enum.Font.GothamBold

label(
    FEScriptsTab,
    "Animation / Action Scripts",
    UDim2.fromOffset(0, 40),
    UDim2.new(1, 0, 0, 25)
)

local AnimationButton = button(
    FEScriptsTab,
    "Animation",
    UDim2.fromOffset(0, 75),
    UDim2.new(1, 0, 0, 40)
)

local PunchActionButton = button(
    FEScriptsTab,
    "Punch Action",
    UDim2.fromOffset(0, 123),
    UDim2.new(1, 0, 0, 40)
)

AnimationButton.MouseButton1Click:Connect(function()
    task.spawn(function()
        AnimationButton.Text = "Loading..."

        local ok = pcall(function()
            loadstring(game:HttpGet(
                "https://raw.githubusercontent.com/Bac0nHck/Scripts/refs/heads/main/BundleAnimations.lua"
            ))()
        end)

        AnimationButton.Text = ok and "Animation Loaded" or "Load Failed"

        task.delay(2, function()
            if AnimationButton and AnimationButton.Parent then
                AnimationButton.Text = "Animation"
            end
        end)
    end)
end)

PunchActionButton.MouseButton1Click:Connect(function()
    task.spawn(function()
        PunchActionButton.Text = "Loading..."

        local ok = pcall(function()
            loadstring(game:HttpGet(
                "https://raw.githubusercontent.com/platinww/CrustyMain/refs/heads/main/universal/DropKick.lua"
            ))()
        end)

        PunchActionButton.Text = ok and "Punch Action Loaded" or "Load Failed"

        task.delay(2, function()
            if PunchActionButton and PunchActionButton.Parent then
                PunchActionButton.Text = "Punch Action"
            end
        end)
    end)
end)

-- Credit

local CreditTitle = label(
    CreditTab,
    "KEYEYSจัดพักใจ",
    UDim2.fromOffset(0, 80),
    UDim2.new(1, 0, 0, 40)
)

CreditTitle.Font = Enum.Font.GothamBold
CreditTitle.TextSize = 21
CreditTitle.TextXAlignment =
    Enum.TextXAlignment.Center

local Credit = label(
    CreditTab,
    "Created by ตักขี้ tuk",
    UDim2.fromOffset(0, 125),
    UDim2.new(1, 0, 0, 30)
)

Credit.TextXAlignment =
    Enum.TextXAlignment.Center

Credit.TextColor3 =
    Color3.fromRGB(180, 180, 190)

-- Player Updates

local function watchCharacter(player)
    connect(player.CharacterAdded, function()
        task.wait(0.5)

        refreshESP()

        if spectatingPlayer == player then
            spectate(player)
        end
    end)
end

for _, player in ipairs(Players:GetPlayers()) do
    if player ~= LocalPlayer then
        watchCharacter(player)
    end
end

connect(Players.PlayerAdded, function(player)
    watchCharacter(player)

    task.defer(function()
        refreshSpectateList()
        refreshESPList()
        refreshESP()
    end)
end)

connect(Players.PlayerRemoving, function(player)
    removeESP(player)

    if selectedPlayer == player then
        selectedPlayer = nil
        SelectedText.Text = "Selected: None"
    end

    if spectatingPlayer == player then
        stopSpectate()
    end

    task.defer(function()
        refreshSpectateList()
        refreshESPList()
        refreshESP()
    end)
end)

connect(LocalPlayer.CharacterAdded, function()
    task.wait(0.5)

    table.clear(noclipParts)

    rodNoFloatSince = nil
    lastCast = 0
    noRodNotified = false

    clearFloatESP()
    lastESPFloat = nil
    lastESPHitbox = nil

    if anchorEnabled then
        setAnchor(true)
    end

    if jumpAirEnabled then
        jumpAirOriginalJumpEnabled = nil
        setJumpAir(true)
    end

    if rgbPlayerEnabled then
        table.clear(rgbOriginalColors)
        setRGBPlayer(true)
    end

    if spinEnabled then
        spinOriginalAutoRotate = nil
        setSpin(true)
    end

    if not spectatingPlayer then
        stopSpectate()
    end
end)

-- Minimize / Drag state
env.KEYEYS_UI_STATE = {
    minimized = false,
    normalSize = Main.Size,
    dragging = false,
    dragStart = nil,
    startPos = nil,
    rgbThemeAccumulator = 0
}

Minimize.MouseButton1Click:Connect(function()
    local state = env.KEYEYS_UI_STATE
    state.minimized = not state.minimized
    Sidebar.Visible = not state.minimized
    Content.Visible = not state.minimized

    if state.minimized then
        Main.Size = UDim2.fromOffset(420, 45)
        Minimize.Text = "+"
    else
        Main.Size = state.normalSize
        Minimize.Text = "—"
    end
end)

-- Drag

Top.InputBegan:Connect(function(input)
    if input.UserInputType
        == Enum.UserInputType.MouseButton1
        or input.UserInputType
        == Enum.UserInputType.Touch then

        local state = env.KEYEYS_UI_STATE
        state.dragging = true
        state.dragStart = input.Position
        state.startPos = Main.Position
    end
end)

Top.InputEnded:Connect(function(input)
    if input.UserInputType
        == Enum.UserInputType.MouseButton1
        or input.UserInputType
        == Enum.UserInputType.Touch then

        env.KEYEYS_UI_STATE.dragging = false
    end
end)

connect(UIS.InputChanged, function(input)
    local state = env.KEYEYS_UI_STATE
    if not state.dragging then
        return
    end

    if input.UserInputType
        == Enum.UserInputType.MouseMovement
        or input.UserInputType
        == Enum.UserInputType.Touch then

        local delta = input.Position - state.dragStart

        Main.Position = UDim2.new(
            state.startPos.X.Scale,
            state.startPos.X.Offset + delta.X,
            state.startPos.Y.Scale,
            state.startPos.Y.Offset + delta.Y
        )
    end
end)

-- RGB UI Theme

connect(RunService.RenderStepped, function(dt)
    local state = env.KEYEYS_UI_STATE
    state.rgbThemeAccumulator += dt
    if state.rgbThemeAccumulator < 0.035 then
        return
    end
    state.rgbThemeAccumulator = 0

    local hue = (os.clock() * 0.08) % 1
    local function rgb(offset, saturation, value)
        return Color3.fromHSV((hue + offset) % 1, saturation, value)
    end

    for _, obj in ipairs(Main:GetDescendants()) do
        if obj:IsA("TextButton") then
            obj.BackgroundColor3 = rgb(0.12, 0.82, 0.40)
        elseif obj:IsA("TextBox") then
            obj.BackgroundColor3 = rgb(0.18, 0.75, 0.34)
        elseif obj:IsA("ScrollingFrame") and obj.BackgroundTransparency < 1 then
            obj.BackgroundColor3 = rgb(0.06, 0.78, 0.28)
        elseif obj:IsA("Frame") and obj.BackgroundTransparency < 1 then
            obj.BackgroundColor3 = rgb(0.03, 0.78, 0.30)
        end
    end

    Main.BackgroundColor3 = rgb(0, 0.82, 0.24)
    Top.BackgroundColor3 = rgb(0.04, 0.86, 0.34)
    Sidebar.BackgroundColor3 = rgb(0.09, 0.82, 0.28)
    MainStroke.Color = rgb(0.18, 1, 1)
    Minimize.BackgroundColor3 = rgb(0.28, 0.90, 0.50)
    Close.BackgroundColor3 = rgb(0.84, 0.90, 0.55)
    FlySpeedFill.BackgroundColor3 = rgb(0.42, 1, 1)
    SpinSpeedFill.BackgroundColor3 = rgb(0.62, 1, 1)
    FlySpeedKnob.BackgroundColor3 = Color3.new(1, 1, 1)
    SpinSpeedKnob.BackgroundColor3 = Color3.new(1, 1, 1)

    for tabName, btn in pairs(TabButtons) do
        local active = Tabs[tabName] and Tabs[tabName].Visible
        btn.BackgroundColor3 = rgb(
            active and 0.32 or 0.14,
            active and 0.96 or 0.78,
            active and 0.62 or 0.36
        )
    end
end)

-- Cleanup

env.KEYEYS_CLEANUP = function()
    if closed then
        return
    end

    closed = true

    stopSpectate()

    setAutoFish(false)
    setFloatLoop(false)
    setAnchor(false)
    setLockMouse(false)
    setLockScreen(false)
    setBypassNoclip(false)
    setBypassInfjump(false)
    setJumpAir(false)
    setRGBPlayer(false)
    setSpin(false)

    clearVoiceESP()
    clearFloatESP()

    for player in pairs(espObjects) do
        removeESP(player)
    end

    pcall(function()
        LocalPlayer.DevCameraOcclusionMode =
            originalOcclusion
    end)

    for _, c in ipairs(connections) do
        pcall(function()
            c:Disconnect()
        end)
    end

    table.clear(connections)

    if Gui then
        Gui:Destroy()
    end

    env.KEYEYS_UI_STATE = nil
end

Close.MouseButton1Click:Connect(env.KEYEYS_CLEANUP)

refreshSpectateList()
refreshESPList()

Tabs.Players.Visible = true
TabButtons.Players.BackgroundColor3 =
    Color3.fromRGB(55, 55, 68)
