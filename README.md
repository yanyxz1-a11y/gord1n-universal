-- ==================================================
-- GORD1N UNIVERSAL: AIM + ESP + PLAYER + CONFIGS
-- ==================================================

-- SERVIÇOS
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Workspace = game:GetService("Workspace")
local CoreGui = game:GetService("CoreGui")
local VirtualInputManager = game:GetService("VirtualInputManager")

local LocalPlayer = Players.LocalPlayer
local Camera = Workspace.CurrentCamera

-- RECURSOS DO EXECUTOR
local HAS_DRAWING = pcall(function() return Drawing.new end) == true
local HAS_VIM = typeof(VirtualInputManager) ~= "nil"
local HAS_MOUSE1CLICK = typeof(mouse1click) == "function"

-- CONFIGURAÇÕES (TUDO DESLIGADO POR PADRÃO)
local CFG = {
    LEGIBOT_ENABLED = false,
    RAGE_ENABLED    = false,
    AIM_FOV_SHOW    = false,
    AIM_WALL        = false,
    AIM_TEAM        = false,
    AIM_FOV         = 160,
    AIM_FOV_MIN     = 60,
    AIM_FOV_MAX     = 300,
    AIM_SMOOTH      = 15,
    AIM_SMOOTH_MIN  = 1,
    AIM_SMOOTH_MAX  = 80,
    AIM_COLOR       = Color3.fromRGB(255, 0, 0),
    AIM_PART        = "Head",
    
    ESP_ENABLED     = false,
    ESP_TEAM        = false,
    ESP_BOX         = false,
    ESP_NAME        = false,
    ESP_SKELETON    = false,
    ESP_COLOR       = Color3.fromRGB(255, 0, 0),
    
    WALKSPEED_ENABLED = false,
    WALKSPEED_VALUE   = 50,
    FLY_ENABLED   = false,
    FLY_SPEED     = 50,
    NOCLIP_ENABLED  = false,
    INFINITY_JUMP_ENABLED = false,
    INFINITY_JUMP_POWER = 50,
    SPINBOT_ENABLED   = false,
    SPIN_SPEED        = 20,
    
    TRIG_ENABLED = false,
    TRIG_TEAM    = false,
    TRIG_DELAY   = 0.05,
    
    TOGGLE_KEY = Enum.KeyCode.Insert,
}

-- ESTADO GLOBAL
local espCache = {}
local aimTarget = nil
local isLegibotHeld = false
local fovCircle = nil
local fovStroke = nil
local screenGui = nil
local mainFrame = nil
local currentTab = "AIM"
local SCRIPT_DESTROYED = false
local waitingForMenuKey = false
local keyBtnRef = nil
local isDraggingSlider = false
local isDraggingWindow = false
local dragOffset = Vector2.zero

local flyConn = nil
local noclipConn = nil
local infJumpConn = nil
local spinConn = nil
local inputBeganConn = nil
local inputChangedConn = nil
local inputEndedConn = nil

-- UTILS
local function isTeammate(player, check)
    if not check then return false end
    if player.Team and LocalPlayer.Team then return player.Team == LocalPlayer.Team end
    if player.TeamColor and LocalPlayer.TeamColor then return player.TeamColor == LocalPlayer.TeamColor end
    return false
end

local function newDrawing(className, props)
    if not HAS_DRAWING then return nil end
    local ok, obj = pcall(function()
        local d = Drawing.new(className)
        for k, v in pairs(props) do d[k] = v end
        return d
    end)
    return ok and obj or nil
end

-- =================== ESP ===================
local BONES = {
    R15 = {
        {"Head","UpperTorso"},{"UpperTorso","LowerTorso"},
        {"UpperTorso","LeftUpperArm"},{"LeftUpperArm","LeftLowerArm"},
        {"UpperTorso","RightUpperArm"},{"RightUpperArm","RightLowerArm"},
        {"LowerTorso","LeftUpperLeg"},{"LeftUpperLeg","LeftLowerLeg"},
        {"LowerTorso","RightUpperLeg"},{"RightUpperLeg","RightLowerLeg"}
    },
    R6 = {
        {"Head","Torso"},{"Torso","Left Arm"},{"Torso","Right Arm"},
        {"Torso","Left Leg"},{"Torso","Right Leg"}
    }
}

local function removeESP(plr)
    local d = espCache[plr]
    if not d then return end
    if d.Name then d.Name:Remove() end
    if d.Box then d.Box:Remove() end
    if d.Skeleton then
        for _, l in pairs(d.Skeleton) do l:Remove() end
    end
    espCache[plr] = nil
end

local function setupESP(plr)
    if plr == LocalPlayer then return end
    local function onChar(char)
        removeESP(plr)
        local hum = char:WaitForChild("Humanoid", 10)
        if not hum then return end
        local rig = (hum.RigType == Enum.HumanoidRigType.R15) and "R15" or "R6"
        
        local data = {
            Name = newDrawing("Text", {Size=16, Center=true, Outline=true, Color=CFG.ESP_COLOR, Visible=false}),
            Box  = newDrawing("Square", {Thickness=1, Color=CFG.ESP_COLOR, Filled=false, Visible=false}),
            Skeleton = {}
        }
        for _, conn in ipairs(BONES[rig]) do
            data.Skeleton[conn[1]..conn[2]] = newDrawing("Line", {Thickness=1, Color=CFG.ESP_COLOR, Visible=false})
        end
        espCache[plr] = data
    end
    plr.CharacterAdded:Connect(onChar)
    if plr.Character then onChar(plr.Character) end
end

-- Inicializa players já no jogo
for _, p in ipairs(Players:GetPlayers()) do setupESP(p) end

-- Atualiza automaticamente quando alguém entra ou muda de equipe/personagem
Players.PlayerAdded:Connect(setupESP)
Players.PlayerRemoving:Connect(removeESP)

-- =================== AIMBOT ===================
local function aimIsTeammate(p) return isTeammate(p, CFG.AIM_TEAM) end

local function hasLineOfSight(p, origin, dest)
    local rp = RaycastParams.new()
    rp.FilterType = Enum.RaycastFilterType.Exclude
    rp.FilterDescendantsInstances = {LocalPlayer.Character, p.Character}
    local res = Workspace:Raycast(origin, dest - origin, rp)
    return res == nil
end

local function getAimPart(char)
    if CFG.AIM_PART == "Head" then
        return char:FindFirstChild("Head")
    elseif CFG.AIM_PART == "HumanoidRootPart" then
        return char:FindFirstChild("HumanoidRootPart")
    elseif CFG.AIM_PART == "Legs" then
        local leftFoot = char:FindFirstChild("LeftFoot")
        local rightFoot = char:FindFirstChild("RightFoot")
        local leftLowerLeg = char:FindFirstChild("LeftLowerLeg")
        local rightLowerLeg = char:FindFirstChild("RightLowerLeg")
        return leftFoot or rightFoot or leftLowerLeg or rightLowerLeg or char:FindFirstChild("HumanoidRootPart")
    end
    return char:FindFirstChild("Head")
end

local function enemyInFOV(p)
    if aimIsTeammate(p) then return false end
    local char = p.Character
    if not char then return false end
    local hum = char:FindFirstChildOfClass("Humanoid")
    local targetPart = getAimPart(char)
    if not hum or hum.Health <= 0 or not targetPart then return false end
    
    local cam = Workspace.CurrentCamera
    local pos, onScreen = cam:WorldToViewportPoint(targetPart.Position)
    if not onScreen then return false end
    if not fovCircle then return false end
    
    local center = fovCircle.AbsolutePosition + (fovCircle.AbsoluteSize / 2)
    local radius = fovCircle.AbsoluteSize.X / 2
    if (Vector2.new(pos.X, pos.Y) - center).Magnitude > radius then return false end
    
    if CFG.AIM_WALL then
        return hasLineOfSight(p, cam.CFrame.Position, targetPart.Position)
    end
    return true
end

local function updateAimbotTarget()
    if aimTarget and enemyInFOV(aimTarget) then return end
    aimTarget = nil
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= LocalPlayer and enemyInFOV(p) then
            aimTarget = p
            return
        end
    end
end

-- =================== TRIGGERBOT ===================
local function trigIsEnemy(p)
    if p == LocalPlayer then return false end
    return not isTeammate(p, CFG.TRIG_TEAM)
end

local function getTargetFromPart(part)
    if not part then return nil end
    local char = part:FindFirstAncestorOfClass("Model")
    if not char or char == LocalPlayer.Character then return nil end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hum or hum.Health <= 0 then return nil end
    local plr = Players:GetPlayerFromCharacter(char)
    if plr and trigIsEnemy(plr) then return plr end
    return nil
end

local lastClick = 0
local function doClick()
    local mp = UserInputService:GetMouseLocation()
    if HAS_VIM then
        local ok = pcall(function()
            VirtualInputManager:SendMouseButtonEvent(mp.X, mp.Y, 0, true, game, 1)
            task.delay(0.015, function()
                VirtualInputManager:SendMouseButtonEvent(mp.X, mp.Y, 0, false, game, 1)
            end)
        end)
        if ok then return end
    end
    if HAS_MOUSE1CLICK then
        mouse1click()
        return
    end
    local char = LocalPlayer.Character
    if char then
        local tool = char:FindFirstChildOfClass("Tool")
        if tool then tool:Activate() end
    end
end

-- =================== PLAYER ===================
local function startFly()
    if flyConn then flyConn:Disconnect() end
    flyConn = RunService.RenderStepped:Connect(function(dt)
        if SCRIPT_DESTROYED then return end
        if not CFG.FLY_ENABLED then return end
        local char = LocalPlayer.Character
        local hrp = char and char:FindFirstChild("HumanoidRootPart")
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        if not hrp or not hum then return end
        hum.PlatformStand = true
        
        local camCF = Camera.CFrame
        local moveDir = Vector3.zero
        if UserInputService:IsKeyDown(Enum.KeyCode.W) then moveDir += camCF.LookVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.S) then moveDir -= camCF.LookVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.A) then moveDir -= camCF.RightVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.D) then moveDir += camCF.RightVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.Space) then moveDir += Vector3.new(0,1,0) end
        if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) then moveDir -= Vector3.new(0,1,0) end
        
        if moveDir.Magnitude > 0 then moveDir = moveDir.Unit end
        hrp.Velocity = moveDir * CFG.FLY_SPEED
    end)
end

local function stopFly()
    if flyConn then flyConn:Disconnect(); flyConn = nil end
    local char = LocalPlayer.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    if hum then hum.PlatformStand = false end
    if hrp then hrp.Velocity = Vector3.zero end
end

local function startNoclip()
    if noclipConn then noclipConn:Disconnect() end
    noclipConn = RunService.Stepped:Connect(function()
        if SCRIPT_DESTROYED then return end
        if not CFG.NOCLIP_ENABLED then return end
        local char = LocalPlayer.Character
        if char then
            for _, part in ipairs(char:GetDescendants()) do
                if part:IsA("BasePart") then part.CanCollide = false end
            end
        end
    end)
end

local function stopNoclip()
    if noclipConn then noclipConn:Disconnect(); noclipConn = nil end
    local char = LocalPlayer.Character
    if char then
        for _, part in ipairs(char:GetDescendants()) do
            if part:IsA("BasePart") then part.CanCollide = true end
        end
    end
end

local function startInfinityJump()
    if infJumpConn then infJumpConn:Disconnect() end
    infJumpConn = UserInputService.JumpRequest:Connect(function()
        if SCRIPT_DESTROYED then return end
        if not CFG.INFINITY_JUMP_ENABLED then return end
        local char = LocalPlayer.Character
        local hrp = char and char:FindFirstChild("HumanoidRootPart")
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        if hrp and hum then
            hum:ChangeState(Enum.HumanoidStateType.Jumping)
            hrp.Velocity = Vector3.new(hrp.Velocity.X, CFG.INFINITY_JUMP_POWER, hrp.Velocity.Z)
        end
    end)
end

local function stopInfinityJump()
    if infJumpConn then infJumpConn:Disconnect(); infJumpConn = nil end
end

local function startSpinbot()
    if spinConn then spinConn:Disconnect() end
    spinConn = RunService.RenderStepped:Connect(function(dt)
        if SCRIPT_DESTROYED then return end
        if not CFG.SPINBOT_ENABLED then return end
        local char = LocalPlayer.Character
        local hrp = char and char:FindFirstChild("HumanoidRootPart")
        if not hrp then return end
        hrp.CFrame = hrp.CFrame * CFrame.Angles(0, math.rad(CFG.SPIN_SPEED * dt * 60), 0)
    end)
end

local function stopSpinbot()
    if spinConn then spinConn:Disconnect(); spinConn = nil end
end

-- =================== DESTRUIR SCRIPT ===================
local function destroyScript()
    SCRIPT_DESTROYED = true
    stopFly()
    stopNoclip()
    stopInfinityJump()
    stopSpinbot()
    
    if inputBeganConn then inputBeganConn:Disconnect() end
    if inputChangedConn then inputChangedConn:Disconnect() end
    if inputEndedConn then inputEndedConn:Disconnect() end
    
    for plr, data in pairs(espCache) do removeESP(plr) end
    espCache = {}
    
    if fovCircle then fovCircle:Remove(); fovCircle = nil end
    if fovStroke then fovStroke:Remove(); fovStroke = nil end
    
    if screenGui then screenGui:Destroy(); screenGui = nil end
    mainFrame = nil
end

-- =================== GUI PRINCIPAL ===================
local function getContainer()
    local ok, cg = pcall(function() return CoreGui end)
    if ok and cg then return cg end
    
    local pg = LocalPlayer:FindFirstChild("PlayerGui")
    if pg then return pg end
    
    if typeof(gethui) == "function" then
        local ok2, hui = pcall(gethui)
        if ok2 and hui then return hui end
    end
    return nil
end

local function switchTab(tabName)
    currentTab = tabName
    local aimContainer = mainFrame:FindFirstChild("AimContainer")
    local espContainer = mainFrame:FindFirstChild("EspContainer")
    local plrContainer = mainFrame:FindFirstChild("PlayerContainer")
    local cfgContainer = mainFrame:FindFirstChild("ConfigsContainer")
    
    if aimContainer then aimContainer.Visible = false end
    if espContainer then espContainer.Visible = false end
    if plrContainer then plrContainer.Visible = false end
    if cfgContainer then cfgContainer.Visible = false end
    
    local btnAim = mainFrame:FindFirstChild("BtnAim")
    local btnEsp = mainFrame:FindFirstChild("BtnEsp")
    local btnPlr = mainFrame:FindFirstChild("BtnPlr")
    local btnCfg = mainFrame:FindFirstChild("BtnCfg")
    
    if btnAim then btnAim.BackgroundColor3 = Color3.fromRGB(30, 0, 0) end
    if btnEsp then btnEsp.BackgroundColor3 = Color3.fromRGB(30, 0, 0) end
    if btnPlr then btnPlr.BackgroundColor3 = Color3.fromRGB(30, 0, 0) end
    if btnCfg then btnCfg.BackgroundColor3 = Color3.fromRGB(30, 0, 0) end
    
    if tabName == "AIM" and aimContainer then aimContainer.Visible = true end
    if tabName == "ESP" and espContainer then espContainer.Visible = true end
    if tabName == "PLAYER" and plrContainer then plrContainer.Visible = true end
    if tabName == "CONFIGS" and cfgContainer then cfgContainer.Visible = true end
end

local function createGUI()
    local container = getContainer()
    if not container then return end
    
    local old = container:FindFirstChild("Gord1nUniversal")
    if old then old:Destroy() end
    
    screenGui = Instance.new("ScreenGui")
    screenGui.Name = "Gord1nUniversal"
    screenGui.ResetOnSpawn = false
    screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    screenGui.DisplayOrder = 999999
    screenGui.IgnoreGuiInset = true
    screenGui.Parent = container
    
    mainFrame = Instance.new("Frame")
    mainFrame.Name = "MainFrame"
    mainFrame.Size = UDim2.new(0, 300, 0, 720)
    mainFrame.Position = UDim2.new(0.02, 0, 0.05, 0)
    mainFrame.BackgroundColor3 = Color3.fromRGB(10, 0, 0)
    mainFrame.BorderSizePixel = 0
    mainFrame.Active = true
    mainFrame.Draggable = false
    mainFrame.Visible = true
    mainFrame.Parent = screenGui
    Instance.new("UICorner", mainFrame).CornerRadius = UDim.new(0, 10)
    
    local stroke = Instance.new("UIStroke", mainFrame)
    stroke.Color = Color3.fromRGB(120, 0, 0)
    stroke.Thickness = 2
    
    local gradient = Instance.new("UIGradient")
    gradient.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, Color3.fromRGB(25, 0, 0)),
        ColorSequenceKeypoint.new(0.5, Color3.fromRGB(50, 0, 0)),
        ColorSequenceKeypoint.new(1, Color3.fromRGB(10, 0, 0)),
    })
    gradient.Rotation = 90
    gradient.Parent = mainFrame
    
    local title = Instance.new("TextLabel")
    title.Size = UDim2.new(1, -80, 0, 28)
    title.Position = UDim2.new(0, 10, 0, 6)
    title.BackgroundTransparency = 1
    title.Text = "Gord1n Universal"
    title.TextColor3 = Color3.fromRGB(255, 60, 60)
    title.Font = Enum.Font.GothamBold
    title.TextSize = 15
    title.TextXAlignment = Enum.TextXAlignment.Left
    title.Parent = mainFrame
    
    local btnClose = Instance.new("TextButton")
    btnClose.Size = UDim2.fromOffset(26, 26)
    btnClose.Position = UDim2.new(1, -32, 0, 6)
    btnClose.BackgroundColor3 = Color3.fromRGB(150, 0, 0)
    btnClose.Text = "X"
    btnClose.TextColor3 = Color3.new(1,1,1)
    btnClose.Font = Enum.Font.GothamBold
    btnClose.TextSize = 16
    btnClose.BorderSizePixel = 0
    btnClose.Parent = mainFrame
    Instance.new("UICorner", btnClose).CornerRadius = UDim.new(0, 8)
    btnClose.MouseButton1Click:Connect(function() destroyScript() end)
    
    -- Abas (todas vermelho escuro)
    local tabBar = Instance.new("Frame")
    tabBar.Size = UDim2.new(1, -20, 0, 32)
    tabBar.Position = UDim2.new(0, 10, 0, 40)
    tabBar.BackgroundTransparency = 1
    tabBar.Parent = mainFrame
    
    local btnAim = Instance.new("TextButton")
    btnAim.Name = "BtnAim"
    btnAim.Size = UDim2.new(0.25, -4, 1, 0)
    btnAim.Position = UDim2.new(0, 0, 0, 0)
    btnAim.BackgroundColor3 = Color3.fromRGB(30, 0, 0)
    btnAim.Text = "AIM"
    btnAim.TextColor3 = Color3.fromRGB(150, 150, 150)
    btnAim.Font = Enum.Font.GothamBold
    btnAim.TextSize = 13
    btnAim.BorderSizePixel = 0
    btnAim.Parent = tabBar
    Instance.new("UICorner", btnAim).CornerRadius = UDim.new(0, 6)
    btnAim.MouseButton1Click:Connect(function() switchTab("AIM") end)
    
    local btnEsp = Instance.new("TextButton")
    btnEsp.Name = "BtnEsp"
    btnEsp.Size = UDim2.new(0.25, -4, 1, 0)
    btnEsp.Position = UDim2.new(0.25, 2, 0, 0)
    btnEsp.BackgroundColor3 = Color3.fromRGB(30, 0, 0)
    btnEsp.Text = "ESP"
    btnEsp.TextColor3 = Color3.fromRGB(150, 150, 150)
    btnEsp.Font = Enum.Font.GothamBold
    btnEsp.TextSize = 13
    btnEsp.BorderSizePixel = 0
    btnEsp.Parent = tabBar
    Instance.new("UICorner", btnEsp).CornerRadius = UDim.new(0, 6)
    btnEsp.MouseButton1Click:Connect(function() switchTab("ESP") end)
    
    local btnPlr = Instance.new("TextButton")
    btnPlr.Name = "BtnPlr"
    btnPlr.Size = UDim2.new(0.25, -4, 1, 0)
    btnPlr.Position = UDim2.new(0.5, 4, 0, 0)
    btnPlr.BackgroundColor3 = Color3.fromRGB(30, 0, 0)
    btnPlr.Text = "PLAYER"
    btnPlr.TextColor3 = Color3.fromRGB(150, 150, 150)
    btnPlr.Font = Enum.Font.GothamBold
    btnPlr.TextSize = 13
    btnPlr.BorderSizePixel = 0
    btnPlr.Parent = tabBar
    Instance.new("UICorner", btnPlr).CornerRadius = UDim.new(0, 6)
    btnPlr.MouseButton1Click:Connect(function() switchTab("PLAYER") end)
    
    local btnCfg = Instance.new("TextButton")
    btnCfg.Name = "BtnCfg"
    btnCfg.Size = UDim2.new(0.25, -4, 1, 0)
    btnCfg.Position = UDim2.new(0.75, 6, 0, 0)
    btnCfg.BackgroundColor3 = Color3.fromRGB(30, 0, 0)
    btnCfg.Text = "CONFIGS"
    btnCfg.TextColor3 = Color3.fromRGB(150, 150, 150)
    btnCfg.Font = Enum.Font.GothamBold
    btnCfg.TextSize = 12
    btnCfg.BorderSizePixel = 0
    btnCfg.Parent = tabBar
    Instance.new("UICorner", btnCfg).CornerRadius = UDim.new(0, 6)
    btnCfg.MouseButton1Click:Connect(function() switchTab("CONFIGS") end)
    
    -- Containers
    local aimContainer = Instance.new("Frame")
    aimContainer.Name = "AimContainer"
    aimContainer.Size = UDim2.new(1, -20, 1, -120)
    aimContainer.Position = UDim2.new(0, 10, 0, 78)
    aimContainer.BackgroundTransparency = 1
    aimContainer.Visible = true
    aimContainer.Parent = mainFrame
    
    local espContainer = Instance.new("Frame")
    espContainer.Name = "EspContainer"
    espContainer.Size = UDim2.new(1, -20, 1, -120)
    espContainer.Position = UDim2.new(0, 10, 0, 78)
    espContainer.BackgroundTransparency = 1
    espContainer.Visible = false
    espContainer.Parent = mainFrame
    
    local plrContainer = Instance.new("Frame")
    plrContainer.Name = "PlayerContainer"
    plrContainer.Size = UDim2.new(1, -20, 1, -120)
    plrContainer.Position = UDim2.new(0, 10, 0, 78)
    plrContainer.BackgroundTransparency = 1
    plrContainer.Visible = false
    plrContainer.Parent = mainFrame
    
    local cfgContainer = Instance.new("Frame")
    cfgContainer.Name = "ConfigsContainer"
    cfgContainer.Size = UDim2.new(1, -20, 1, -120)
    cfgContainer.Position = UDim2.new(0, 10, 0, 78)
    cfgContainer.BackgroundTransparency = 1
    cfgContainer.Visible = false
    cfgContainer.Parent = mainFrame
    
    local cw = 270
    local cx = 10
    
    local function addToggle(parent, text, key, refY, onStateChange)
        local btn = Instance.new("TextButton")
        btn.Size = UDim2.new(0, cw, 0, 24)
        btn.Position = UDim2.new(0, cx, 0, refY)
        btn.BackgroundColor3 = CFG[key] and Color3.fromRGB(60, 0, 0) or Color3.fromRGB(30, 0, 0)
        btn.Text = text .. ": " .. (CFG[key] and "ON" or "OFF")
        btn.TextColor3 = Color3.new(1, 1, 1)
        btn.Font = Enum.Font.GothamSemibold
        btn.TextSize = 12
        btn.BorderSizePixel = 0
        btn.Parent = parent
        Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)
        btn.MouseButton1Click:Connect(function()
            CFG[key] = not CFG[key]
            btn.Text = text .. ": " .. (CFG[key] and "ON" or "OFF")
            btn.BackgroundColor3 = CFG[key] and Color3.fromRGB(60, 0, 0) or Color3.fromRGB(30, 0, 0)
            if onStateChange then onStateChange(CFG[key]) end
        end)
        return refY + 28
    end
    
    local function addLabel(parent, text, refY, color)
        local lbl = Instance.new("TextLabel")
        lbl.Size = UDim2.new(0, cw, 0, 16)
        lbl.Position = UDim2.new(0, cx, 0, refY)
        lbl.BackgroundTransparency = 1
        lbl.Text = text
        lbl.TextColor3 = color or Color3.fromRGB(200, 100, 100)
        lbl.Font = Enum.Font.GothamBold
        lbl.TextSize = 11
        lbl.TextXAlignment = Enum.TextXAlignment.Left
        lbl.Parent = parent
        return refY + 18
    end
    
    local function addSlider(parent, label, key, minV, maxV, refY)
        local lbl = Instance.new("TextLabel")
        lbl.Size = UDim2.new(0, cw, 0, 16)
        lbl.Position = UDim2.new(0, cx, 0, refY)
        lbl.BackgroundTransparency = 1
        lbl.Text = label .. ": " .. CFG[key]
        lbl.TextColor3 = Color3.fromRGB(255, 100, 100)
        lbl.Font = Enum.Font.Gotham
        lbl.TextSize = 12
        lbl.TextXAlignment = Enum.TextXAlignment.Left
        lbl.Parent = parent
        local refY2 = refY + 16
        
        local bar = Instance.new("Frame")
        bar.Size = UDim2.new(0, cw, 0, 8)
        bar.Position = UDim2.new(0, cx, 0, refY2)
        bar.BackgroundColor3 = Color3.fromRGB(40, 0, 0)
        bar.BorderSizePixel = 0
        bar.Parent = parent
        Instance.new("UICorner", bar).CornerRadius = UDim.new(1, 0)
        
        local fill = Instance.new("Frame")
        fill.Size = UDim2.new((CFG[key] - minV) / (maxV - minV), 0, 1, 0)
        fill.BackgroundColor3 = Color3.fromRGB(180, 0, 0)
        fill.BorderSizePixel = 0
        fill.Parent = bar
        Instance.new("UICorner", fill).CornerRadius = UDim.new(1, 0)
        
        local knob = Instance.new("Frame")
        knob.Size = UDim2.fromOffset(16, 16)
        knob.AnchorPoint = Vector2.new(0.5, 0.5)
        knob.Position = UDim2.new((CFG[key] - minV) / (maxV - minV), 0, 0.5, 0)
        knob.BackgroundColor3 = Color3.fromRGB(255, 60, 60)
        knob.BorderSizePixel = 0
        knob.Parent = bar
        Instance.new("UICorner", knob).CornerRadius = UDim.new(1, 0)
        
        local dragging = false
        local function update(pct)
            pct = math.clamp(pct, 0, 1)
            local val = math.floor((minV + (maxV - minV) * pct) * 10) / 10
            CFG[key] = val
            lbl.Text = label .. ": " .. val
            fill.Size = UDim2.new(pct, 0, 1, 0)
            knob.Position = UDim2.new(pct, 0, 0.5, 0)
            if key == "AIM_FOV" and fovCircle then fovCircle.Size = UDim2.fromOffset(val, val) end
        end
        
        bar.InputBegan:Connect(function(input)
            if SCRIPT_DESTROYED then return end
            if input.UserInputType == Enum.UserInputType.MouseButton1 then
                dragging = true
                isDraggingSlider = true
                local pct = (input.Position.X - bar.AbsolutePosition.X) / bar.AbsoluteSize.X
                update(pct)
            end
        end)
        knob.InputBegan:Connect(function(input)
            if SCRIPT_DESTROYED then return end
            if input.UserInputType == Enum.UserInputType.MouseButton1 then
                dragging = true
                isDraggingSlider = true
            end
        end)
        
        return refY2 + 30
    end
    
    local function addDropdown(parent, label, key, options, refY)
        local lbl = Instance.new("TextLabel")
        lbl.Size = UDim2.new(0, cw, 0, 16)
        lbl.Position = UDim2.new(0, cx, 0, refY)
        lbl.BackgroundTransparency = 1
        lbl.Text = label
        lbl.TextColor3 = Color3.fromRGB(200, 100, 100)
        lbl.Font = Enum.Font.GothamBold
        lbl.TextSize = 11
        lbl.TextXAlignment = Enum.TextXAlignment.Left
        lbl.Parent = parent
        local refY2 = refY + 16
        
        local btn = Instance.new("TextButton")
        btn.Size = UDim2.new(0, cw, 0, 26)
        btn.Position = UDim2.new(0, cx, 0, refY2)
        btn.BackgroundColor3 = Color3.fromRGB(20, 0, 0)
        btn.Text = label .. ": " .. CFG[key]
        btn.TextColor3 = Color3.new(1,1,1)
        btn.Font = Enum.Font.GothamSemibold
        btn.TextSize = 12
        btn.BorderSizePixel = 0
        btn.Parent = parent
        Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 8)
        
        local open = false
        local optionBtns = {}
        
        local function closeDropdown()
            open = false
            for _, ob in ipairs(optionBtns) do ob.Visible = false end
        end
        
        btn.MouseButton1Click:Connect(function()
            if open then closeDropdown() else
                open = true
                for i, opt in ipairs(options) do
                    local ob = optionBtns[i]
                    if ob then
                        ob.Visible = true
                        ob.Position = UDim2.new(0, cx, 0, refY2 + 30 + ((i-1) * 26))
                    end
                end
            end
        end)
        
        for i, opt in ipairs(options) do
            local ob = Instance.new("TextButton")
            ob.Size = UDim2.new(0, cw, 0, 26)
            ob.Position = UDim2.new(0, cx, 0, refY2 + 30 + ((i-1) * 26))
            ob.BackgroundColor3 = Color3.fromRGB(15, 0, 0)
            ob.Text = opt
            ob.TextColor3 = Color3.new(1,1,1)
            ob.Font = Enum.Font.Gotham
            ob.TextSize = 11
            ob.BorderSizePixel = 0
            ob.Visible = false
            ob.Parent = parent
            Instance.new("UICorner", ob).CornerRadius = UDim.new(0, 6)
            ob.MouseButton1Click:Connect(function()
                CFG[key] = opt
                btn.Text = label .. ": " .. opt
                closeDropdown()
            end)
            table.insert(optionBtns, ob)
        end
        
        return refY2 + 30 + (#options * 26) + 10
    end
    
    local function addWarningLabel(parent, text, refY, color)
        local lbl = Instance.new("TextLabel")
        lbl.Size = UDim2.new(0, cw, 0, 20)
        lbl.Position = UDim2.new(0, cx, 0, refY)
        lbl.BackgroundTransparency = 1
        lbl.Text = text
        lbl.TextColor3 = color or Color3.fromRGB(255, 50, 50)
        lbl.Font = Enum.Font.GothamBold
        lbl.TextSize = 12
        lbl.TextXAlignment = Enum.TextXAlignment.Center
        lbl.Parent = parent
        return refY + 24
    end
    
    local function addColorBtn(parent, text, color, refY, onClick)
        local btn = Instance.new("TextButton")
        btn.Size = UDim2.new(0, cw, 0, 24)
        btn.Position = UDim2.new(0, cx, 0, refY)
        btn.BackgroundColor3 = color
        btn.Text = text
        btn.TextColor3 = Color3.new(1,1,1)
        btn.Font = Enum.Font.GothamSemibold
        btn.TextSize = 12
        btn.BorderSizePixel = 0
        btn.Parent = parent
        Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)
        btn.MouseButton1Click:Connect(function() onClick(color) end)
        return refY + 28
    end
    
    -- ========== ABA AIM ==========
    local y = 10
    y = addLabel(aimContainer, "AIMBOT", y, Color3.fromRGB(255, 80, 80))
    y = addToggle(aimContainer, "Legibot", "LEGIBOT_ENABLED", y)
    y = addToggle(aimContainer, "Rage Bot", "RAGE_ENABLED", y)
    y = addWarningLabel(aimContainer, "High ban risk", y, Color3.fromRGB(255, 60, 60))
    y = addToggle(aimContainer, "Show FOV", "AIM_FOV_SHOW", y)
    y = addToggle(aimContainer, "Wallcheck", "AIM_WALL", y)
    y = addToggle(aimContainer, "Team Check", "AIM_TEAM", y)
    y = y + 4
    y = addSlider(aimContainer, "FOV", "AIM_FOV", CFG.AIM_FOV_MIN, CFG.AIM_FOV_MAX, y)
    y = addSlider(aimContainer, "Smooth", "AIM_SMOOTH", CFG.AIM_SMOOTH_MIN, CFG.AIM_SMOOTH_MAX, y)
    y = y + 4
    y = addLabel(aimContainer, "Aim Part", y, Color3.fromRGB(200,100,100))
    y = addDropdown(aimContainer, "Aim Part", "AIM_PART", {"Head", "HumanoidRootPart", "Legs"}, y)
    y = y + 4
    y = addLabel(aimContainer, "FOV Color", y, Color3.fromRGB(200,100,100))
    
    local coresAim = {
        Color3.fromRGB(255,0,0),
        Color3.fromRGB(0,255,0),
        Color3.fromRGB(0,150,255),
        Color3.fromRGB(255,255,0),
        Color3.fromRGB(255,255,255),
    }
    for i, c in ipairs(coresAim) do
        local btn = Instance.new("TextButton")
        btn.Size = UDim2.new(0, 50, 0, 24)
        btn.Position = UDim2.new(0, cx + (i-1)*55, 0, y)
        btn.BackgroundColor3 = c
        btn.Text = ""
        btn.BorderSizePixel = (i == 1) and 2 or 0
        btn.BorderColor3 = Color3.new(1,1,1)
        btn.Parent = aimContainer
        Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)
        btn.MouseButton1Click:Connect(function()
            CFG.AIM_COLOR = c
            if fovStroke then fovStroke.Color = c end
            for _, b in ipairs(aimContainer:GetChildren()) do
                if b:IsA("TextButton") and b.BackgroundColor3 ~= Color3.fromRGB(30,0,0) then b.BorderSizePixel = 0 end
            end
            btn.BorderSizePixel = 2
        end)
    end
    y = y + 34
    
    y = addLabel(aimContainer, "TRIGGERBOT", y, Color3.fromRGB(255, 80, 80))
    y = addToggle(aimContainer, "Triggerbot", "TRIG_ENABLED", y)
    y = addToggle(aimContainer, "Team Check", "TRIG_TEAM", y)
    
    -- ========== ABA ESP ==========
    local yEsp = 10
    yEsp = addLabel(espContainer, "ESP", yEsp, Color3.fromRGB(255, 80, 80))
    yEsp = addToggle(espContainer, "Master ESP", "ESP_ENABLED", yEsp)
    yEsp = addToggle(espContainer, "Team Check", "ESP_TEAM", yEsp)
    yEsp = addToggle(espContainer, "Boxes", "ESP_BOX", yEsp)
    yEsp = addToggle(espContainer, "Names", "ESP_NAME", yEsp)
    yEsp = addToggle(espContainer, "Skeleton", "ESP_SKELETON", yEsp)
    yEsp = yEsp + 6
    
    yEsp = addLabel(espContainer, "ESP Color", yEsp, Color3.fromRGB(200,100,100))
    local coresEsp = {
        {Color3.fromRGB(255, 0, 0), "Red"},
        {Color3.fromRGB(0, 255, 255), "Cyan"},
        {Color3.fromRGB(40, 255, 60), "Green"},
        {Color3.fromRGB(255, 220, 30), "Yellow"},
        {Color3.fromRGB(190, 40, 255), "Purple"},
        {Color3.fromRGB(255, 255, 255), "White"},
    }
    for _, c in ipairs(coresEsp) do
        yEsp = addColorBtn(espContainer, c[2], c[1], yEsp, function(col)
            CFG.ESP_COLOR = col
            for _, data in pairs(espCache) do
                if data.Name then data.Name.Color = col end
                if data.Box then data.Box.Color = col end
                if data.Skeleton then for _, line in pairs(data.Skeleton) do line.Color = col end end
            end
        end)
    end
    
    -- ========== ABA PLAYER ==========
    local yPlr = 10
    yPlr = addLabel(plrContainer, "PLAYER", yPlr, Color3.fromRGB(255, 80, 80))
    yPlr = addToggle(plrContainer, "WalkSpeed", "WALKSPEED_ENABLED", yPlr, function(state)
        if not state then
            local hum = LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
            if hum then hum.WalkSpeed = 16 end
        end
    end)
    yPlr = addSlider(plrContainer, "Speed", "WALKSPEED_VALUE", 16, 200, yPlr)
    yPlr = yPlr + 4
    yPlr = addToggle(plrContainer, "Fly", "FLY_ENABLED", yPlr, function(state)
        if state then startFly() else stopFly() end
    end)
    yPlr = addSlider(plrContainer, "Fly Speed", "FLY_SPEED", 10, 150, yPlr)
    yPlr = yPlr + 4
    yPlr = addToggle(plrContainer, "Noclip", "NOCLIP_ENABLED", yPlr, function(state)
        if state then startNoclip() else stopNoclip() end
    end)
    yPlr = yPlr + 4
    yPlr = addToggle(plrContainer, "Infinity Jump", "INFINITY_JUMP_ENABLED", yPlr, function(state)
        if state then startInfinityJump() else stopInfinityJump() end
    end)
    yPlr = addSlider(plrContainer, "Jump Power", "INFINITY_JUMP_POWER", 20, 200, yPlr)
    yPlr = yPlr + 4
    yPlr = addToggle(plrContainer, "Spinbot", "SPINBOT_ENABLED", yPlr, function(state)
        if state then startSpinbot() else stopSpinbot() end
    end)
    yPlr = addSlider(plrContainer, "Spin Speed", "SPIN_SPEED", 1, 100, yPlr)
    
    -- ========== ABA CONFIGS ==========
    local yCfg = 10
    yCfg = addLabel(cfgContainer, "CONFIGS", yCfg, Color3.fromRGB(255, 80, 80))
    
    keyBtnRef = Instance.new("TextButton")
    keyBtnRef.Name = "KeyBtn"
    keyBtnRef.Size = UDim2.new(0, cw, 0, 30)
    keyBtnRef.Position = UDim2.new(0, cx, 0, yCfg)
    keyBtnRef.BackgroundColor3 = Color3.fromRGB(40, 0, 0)
    keyBtnRef.Text = "Menu Key: " .. tostring(CFG.TOGGLE_KEY.Name)
    keyBtnRef.TextColor3 = Color3.new(1,1,1)
    keyBtnRef.Font = Enum.Font.GothamSemibold
    keyBtnRef.TextSize = 12
    keyBtnRef.BorderSizePixel = 0
    keyBtnRef.Parent = cfgContainer
    Instance.new("UICorner", keyBtnRef).CornerRadius = UDim.new(0, 6)
    local keyStroke = Instance.new("UIStroke", keyBtnRef)
    keyStroke.Color = Color3.fromRGB(80, 0, 0)
    keyStroke.Thickness = 1
    
    keyBtnRef.MouseButton1Click:Connect(function()
        waitingForMenuKey = true
        keyBtnRef.Text = "Menu Key: Press a key..."
        keyBtnRef.BackgroundColor3 = Color3.fromRGB(80, 0, 0)
        keyStroke.Color = Color3.fromRGB(180, 0, 0)
    end)
    
    yCfg = yCfg + 40
    
    local madeBy = Instance.new("TextLabel")
    madeBy.Size = UDim2.new(0, cw, 0, 20)
    madeBy.Position = UDim2.new(0, cx, 0, 680)
    madeBy.BackgroundTransparency = 1
    madeBy.Text = "Made by yanyxz"
    madeBy.TextColor3 = Color3.fromRGB(150, 100, 100)
    madeBy.Font = Enum.Font.GothamBold
    madeBy.TextSize = 12
    madeBy.TextXAlignment = Enum.TextXAlignment.Left
    madeBy.Parent = mainFrame
    
    -- Círculo FOV
    if HAS_DRAWING then
        fovCircle = Instance.new("Frame")
        fovCircle.Name = "FOV"
        fovCircle.Size = UDim2.fromOffset(CFG.AIM_FOV, CFG.AIM_FOV)
        fovCircle.AnchorPoint = Vector2.new(0.5, 0.5)
        fovCircle.Position = UDim2.new(0.5, 0, 0.5, 0)
        fovCircle.BackgroundTransparency = 1
        fovCircle.BorderSizePixel = 0
        fovCircle.ZIndex = 5
        fovCircle.Visible = false
        fovCircle.Parent = screenGui
        Instance.new("UICorner", fovCircle).CornerRadius = UDim.new(0.5, 0)
        
        fovStroke = Instance.new("UIStroke")
        fovStroke.Color = CFG.AIM_COLOR
        fovStroke.Thickness = 2
        fovStroke.Parent = fovCircle
    end
end

createGUI()

-- =================== INPUTS ===================
inputBeganConn = UserInputService.InputBegan:Connect(function(input, processed)
    if SCRIPT_DESTROYED then return end
    
    if waitingForMenuKey then
        if input.UserInputType == Enum.UserInputType.Keyboard then
            local key = input.KeyCode
            if key ~= Enum.KeyCode.Unknown and key ~= Enum.KeyCode.Backspace then
                CFG.TOGGLE_KEY = key
                if keyBtnRef then
                    keyBtnRef.Text = "Menu Key: " .. key.Name
                    keyBtnRef.BackgroundColor3 = Color3.fromRGB(20, 0, 0)
                end
                waitingForMenuKey = false
            end
        end
        return
    end
    
    if input.KeyCode == CFG.TOGGLE_KEY then
        if mainFrame then mainFrame.Visible = not mainFrame.Visible end
    end
    
    if input.UserInputType == Enum.UserInputType.MouseButton2 then
        isLegibotHeld = true
    end
    
    if input.UserInputType == Enum.UserInputType.MouseButton1 and not isDraggingSlider then
        if input.Position.Y < mainFrame.AbsolutePosition.Y + 40 then
            isDraggingWindow = true
            dragOffset = Vector2.new(input.Position.X, input.Position.Y) - mainFrame.AbsolutePosition
        end
    end
end)

inputChangedConn = UserInputService.InputChanged:Connect(function(input)
    if SCRIPT_DESTROYED then return end
    if isDraggingWindow and input.UserInputType == Enum.UserInputType.MouseMovement then
        local vp = Camera.ViewportSize
        local x = math.clamp(input.Position.X - dragOffset.X, 0, vp.X - mainFrame.AbsoluteSize.X)
        local y = math.clamp(input.Position.Y - dragOffset.Y, 0, vp.Y - mainFrame.AbsoluteSize.Y)
        mainFrame.Position = UDim2.fromOffset(x, y)
    end
end)

inputEndedConn = UserInputService.InputEnded:Connect(function(input)
    if SCRIPT_DESTROYED then return end
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        isDraggingSlider = false
        isDraggingWindow = false
    end
    if input.UserInputType == Enum.UserInputType.MouseButton2 then
        isLegibotHeld = false
    end
end)

-- =================== LOOP PRINCIPAL ===================
RunService.RenderStepped:Connect(function(dt)
    if SCRIPT_DESTROYED then return end
    local cam = Workspace.CurrentCamera
    if not cam then return end
    
    if CFG.WALKSPEED_ENABLED then
        local char = LocalPlayer.Character
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        if hum then hum.WalkSpeed = CFG.WALKSPEED_VALUE end
    end
    
    if CFG.ESP_ENABLED and HAS_DRAWING then
        for plr, data in pairs(espCache) do
            local char = plr.Character
            local hrp = char and char:FindFirstChild("HumanoidRootPart")
            local hum = char and char:FindFirstChild("Humanoid")
            local ally = isTeammate(plr, CFG.ESP_TEAM)
            
            local show = char and hrp and hum and hum.Health > 0 and not ally
            if show then
                local pos, onScreen = cam:WorldToViewportPoint(hrp.Position)
                if onScreen then
                    local f = 1 / (pos.Z * math.tan(math.rad(cam.FieldOfView * 0.5)) * 2) * 100
                    local w, h = 40 * f, 60 * f
                    
                    if CFG.ESP_BOX and data.Box then
                        data.Box.Size = Vector2.new(w, h)
                        data.Box.Position = Vector2.new(pos.X - w * 0.5, pos.Y - h * 0.5)
                        data.Box.Visible = true
                    elseif data.Box then data.Box.Visible = false end
                    
                    if CFG.ESP_NAME and data.Name then
                        data.Name.Text = plr.Name
                        data.Name.Position = Vector2.new(pos.X, pos.Y - h * 0.5 - 15)
                        data.Name.Visible = true
                    elseif data.Name then data.Name.Visible = false end
                    
                    if CFG.ESP_SKELETON then
                        local rig = (hum.RigType == Enum.HumanoidRigType.R15) and "R15" or "R6"
                        for _, conn in ipairs(BONES[rig]) do
                            local p1 = char:FindFirstChild(conn[1])
                            local p2 = char:FindFirstChild(conn[2])
                            local line = data.Skeleton[conn[1] .. conn[2]]
                            if p1 and p2 and line then
                                local a, va = cam:WorldToViewportPoint(p1.Position)
                                local b, vb = cam:WorldToViewportPoint(p2.Position)
                                if va and vb then
                                    line.From = Vector2.new(a.X, a.Y)
                                    line.To = Vector2.new(b.X, b.Y)
                                    line.Visible = true
                                else
                                    line.Visible = false
                                end
                            elseif line then line.Visible = false end
                        end
                    end
                else
                    if data.Box then data.Box.Visible = false end
                    if data.Name then data.Name.Visible = false end
                    if data.Skeleton then for _, l in pairs(data.Skeleton) do l.Visible = false end end
                end
            else
                if data.Box then data.Box.Visible = false end
                if data.Name then data.Name.Visible = false end
                if data.Skeleton then for _, l in pairs(data.Skeleton) do l.Visible = false end end
            end
        end
    end
    
    if CFG.LEGIBOT_ENABLED or CFG.RAGE_ENABLED then
        if fovCircle then fovCircle.Visible = CFG.AIM_FOV_SHOW end
        updateAimbotTarget()
        
        local shouldAim = false
        if CFG.RAGE_ENABLED then
            shouldAim = true
        elseif CFG.LEGIBOT_ENABLED and isLegibotHeld then
            shouldAim = true
        end
        
        if shouldAim and aimTarget and aimTarget.Character then
            local targetPart = getAimPart(aimTarget.Character)
            if targetPart then
                local origin = cam.CFrame.Position
                local targetCF = CFrame.lookAt(origin, targetPart.Position)
                local alpha = 1 - math.exp(-CFG.AIM_SMOOTH * dt)
                cam.CFrame = cam.CFrame:Lerp(targetCF, alpha)
            end
        end
    else
        if fovCircle then fovCircle.Visible = false end
    end
    
    if CFG.TRIG_ENABLED then
        local now = os.clock()
        if now - lastClick >= CFG.TRIG_DELAY then
            local mp = UserInputService:GetMouseLocation()
            local ray = cam:ViewportPointToRay(mp.X, mp.Y)
            local rp = RaycastParams.new()
            rp.FilterType = Enum.RaycastFilterType.Exclude
            rp.IgnoreWater = true
            local ignore = {}
            if LocalPlayer.Character then table.insert(ignore, LocalPlayer.Character) end
            rp.FilterDescendantsInstances = ignore
            
            local res = Workspace:Raycast(ray.Origin, ray.Direction * 1500, rp)
            if res and res.Instance then
                local target = getTargetFromPart(res.Instance)
                if target then
                    lastClick = now
                    doClick()
                end
            end
        end
    end
end)
