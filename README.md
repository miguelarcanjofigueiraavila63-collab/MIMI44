--[[
    Blox Fruits Mobile Script Base
    UI: Vermelho/Preto | Texto: Branco
    Requer: executor com getgenv, getgc, hookfunction, firesignal, getconnections
    ATUALIZE REMOTES/PATHS SEMANALMENTE
]]

-- ========== CONFIG ==========
local CONFIG = {
    AutoFarm = false,
    AutoBoss = false,
    AutoFruit = false,
    AutoQuest = true,
    BringMobs = true,
    FastAttack = true,
    NoClip = false,
    WalkSpeed = 16,
    JumpPower = 50,
    FarmDistance = 20,
    BossPriority = {"rip_indra", "Dough King", "Cake Queen", "Darkbeard", "Tide Keeper"},
    FruitList = {"Dragon", "Leopard", "Venom", "Shadow", "Control", "Spirit", "Mammoth", "T-Rex", "Dough", "Kitsune"}
}

-- ========== SERVICES ==========
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Workspace = game:GetService("Workspace")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local VirtualInputManager = game:GetService("VirtualInputManager")
local HttpService = game:GetService("HttpService")
local LocalPlayer = Players.LocalPlayer
local Character = LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()
local Humanoid = Character:WaitForChild("Humanoid")
local RootPart = Character:WaitForChild("HumanoidRootPart")

-- ========== REMOTES (ATUALIZE SEMANALMENTE) ==========
local Remotes = {
    CommF_ = ReplicatedStorage:WaitForChild("Remotes"):WaitForChild("CommF_"),
    CommE_ = ReplicatedStorage:WaitForChild("Remotes"):WaitForChild("CommE_"),
    -- exemplos - VERIFIQUE NO REMOTE SPY:
    -- StartQuest = "StartQuest",
    -- Attack = "Attack",
    -- Teleport = "Teleport",
    -- BuyItem = "BuyItem",
    -- UseItem = "UseItem"
}

-- ========== UTILS ==========
local function GetLevel()
    return LocalPlayer.Data.Level.Value
end

local function GetQuest()
    return LocalPlayer.PlayerGui.Main.Quest.Container.QuestTitle.Title.Text
end

local function GetEnemy(name)
    for _, v in pairs(Workspace.Enemies:GetChildren()) do
        if v.Name == name and v:FindFirstChild("Humanoid") and v.Humanoid.Health > 0 then
            return v
        end
    end
    return nil
end

local function GetNearestEnemy(names, maxDist)
    local nearest, dist = nil, maxDist or CONFIG.FarmDistance
    for _, name in pairs(names) do
        for _, v in pairs(Workspace.Enemies:GetChildren()) do
            if v.Name == name and v:FindFirstChild("HumanoidRootPart") and v:FindFirstChild("Humanoid") and v.Humanoid.Health > 0 then
                local d = (RootPart.Position - v.HumanoidRootPart.Position).Magnitude
                if d < dist then
                    dist, nearest = d, v
                end
            end
        end
    end
    return nearest
end

local function TweenTo(pos, speed)
    speed = speed or 300
    local dist = (RootPart.Position - pos).Magnitude
    local tween = TweenService:Create(RootPart, TweenInfo.new(dist/speed, Enum.EasingStyle.Linear), {CFrame = CFrame.new(pos)})
    tween:Play()
    return tween
end

local function Click()
    VirtualInputManager:SendMouseButtonEvent(0, 0, 0, true, game, 0)
    task.wait(0.01)
    VirtualInputManager:SendMouseButtonEvent(0, 0, 0, false, game, 0)
end

local function EquipTool(name)
    local tool = LocalPlayer.Backpack:FindFirstChild(name) or Character:FindFirstChild(name)
    if tool and tool:IsA("Tool") then
        Humanoid:EquipTool(tool)
    end
    return tool
end

-- ========== FAST ATTACK ==========
local FastAttackConnection
local function ToggleFastAttack(state)
    if state then
        FastAttackConnection = RunService.RenderStepped:Connect(function()
            if not CONFIG.FastAttack then return end
            local tool = Character:FindFirstChildOfClass("Tool")
            if tool and tool:FindFirstChild("Click") then
                tool.Click:FireServer()
            end
        end)
    elseif FastAttackConnection then
        FastAttackConnection:Disconnect()
        FastAttackConnection = nil
    end
end

-- ========== NOCLIP ==========
local NoclipConnection
local function ToggleNoclip(state)
    if state then
        NoclipConnection = RunService.Stepped:Connect(function()
            for _, v in pairs(Character:GetDescendants()) do
                if v:IsA("BasePart") and v.CanCollide then
                    v.CanCollide = false
                end
            end
        end)
    elseif NoclipConnection then
        NoclipConnection:Disconnect()
        NoclipConnection = nil
        for _, v in pairs(Character:GetDescendants()) do
            if v:IsA("BasePart") then v.CanCollide = true end
        end
    end
end

-- ========== AUTO FARM ==========
local FarmThread
local function AutoFarm()
    FarmThread = task.spawn(function()
        while CONFIG.AutoFarm do
            task.wait(0.1)
            if not Character or not RootPart or Humanoid.Health <= 0 then break end
            
            local level = GetLevel()
            local enemyName = "Bandit" -- ATUALIZE POR LEVEL
            if level >= 10 then enemyName = "Monkey" end
            if level >= 20 then enemyName = "Gorilla" end
            -- ADICIONE TODOS OS LEVELS
            
            local enemy = GetEnemy(enemyName)
            if enemy and enemy:FindFirstChild("HumanoidRootPart") then
                -- Bring mobs
                if CONFIG.BringMobs then
                    for _, v in pairs(Workspace.Enemies:GetChildren()) do
                        if v.Name == enemyName and v:FindFirstChild("HumanoidRootPart") and v ~= enemy then
                            v.HumanoidRootPart.CFrame = enemy.HumanoidRootPart.CFrame * CFrame.new(0, 0, 5)
                            v.HumanoidRootPart.Anchored = true
                        end
                    end
                end
                
                -- Tween to enemy
                local targetCFrame = enemy.HumanoidRootPart.CFrame * CFrame.new(0, 5, 5)
                TweenTo(targetCFrame.Position)
                
                -- Attack
                EquipTool("Melee") -- ou "Sword", "Gun", "Blox Fruit"
                Click()
            else
                -- Quest logic
                if CONFIG.AutoQuest then
                    -- Remotes.CommF_:InvokeServer("StartQuest", "QuestName", 1)
                end
            end
        end
    end)
end

-- ========== AUTO BOSS ==========
local BossThread
local function AutoBoss()
    BossThread = task.spawn(function()
        while CONFIG.AutoBoss do
            task.wait(1)
            for _, bossName in pairs(CONFIG.BossPriority) do
                local boss = GetEnemy(bossName)
                if boss and boss:FindFirstChild("HumanoidRootPart") then
                    TweenTo(boss.HumanoidRootPart.Position + Vector3.new(0, 10, 10))
                    EquipTool("Melee")
                    repeat
                        Click()
                        task.wait(0.1)
                    until not boss or boss.Humanoid.Health <= 0 or not CONFIG.AutoBoss
                    break
                end
            end
        end
    end)
end

-- ========== FRUIT COLLECTOR ==========
local FruitThread
local function AutoFruit()
    FruitThread = task.spawn(function()
        while CONFIG.AutoFruit do
            task.wait(2)
            for _, fruit in pairs(Workspace:GetChildren()) do
                if fruit:IsA("Tool") and fruit:FindFirstChild("Handle") then
                    local name = fruit.Name
                    for _, want in pairs(CONFIG.FruitList) do
                        if name:find(want) then
                            TweenTo(fruit.Handle.Position)
                            firetouchinterest(RootPart, fruit.Handle, 0)
                            firetouchinterest(RootPart, fruit.Handle, 1)
                            break
                        end
                    end
                end
            end
            -- Spawned fruits (chão)
            for _, v in pairs(Workspace:GetDescendants()) do
                if v.Name:find("Fruit") and v:IsA("BasePart") then
                    TweenTo(v.Position)
                    firetouchinterest(RootPart, v, 0)
                    firetouchinterest(RootPart, v, 1)
                end
            end
        end
    end)
end

-- ========== UI (VERMELHO/PRETO/BRANCO) ==========
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "BloxFruitsHub"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")

local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Size = UDim2.new(0, 350, 0, 450)
MainFrame.Position = UDim2.new(0.5, -175, 0.5, -225)
MainFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Draggable = true
MainFrame.Parent = ScreenGui

local UICorner = Instance.new("UICorner")
UICorner.CornerRadius = UDim.new(0, 8)
UICorner.Parent = MainFrame

-- Border vermelho
local UIStroke = Instance.new("UIStroke")
UIStroke.Color = Color3.fromRGB(180, 0, 0)
UIStroke.Thickness = 2
UIStroke.Parent = MainFrame

-- Title bar
local TitleBar = Instance.new("Frame")
TitleBar.Name = "TitleBar"
TitleBar.Size = UDim2.new(1, 0, 0, 40)
TitleBar.BackgroundColor3 = Color3.fromRGB(180, 0, 0)
TitleBar.BorderSizePixel = 0
TitleBar.Parent = MainFrame

local TitleCorner = Instance.new("UICorner")
TitleCorner.CornerRadius = UDim.new(0, 8)
TitleCorner.Parent = TitleBar

local TitleFix = Instance.new("Frame")
TitleFix.Size = UDim2.new(1, 0, 0, 12)
TitleFix.Position = UDim2.new(0, 0, 1, -12)
TitleFix.BackgroundColor3 = Color3.fromRGB(180, 0, 0)
TitleFix.BorderSizePixel = 0
TitleFix.Parent = TitleBar

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, -50, 1, 0)
Title.Position = UDim2.new(0, 15, 0, 0)
Title.BackgroundTransparency = 1
Title.Text = "⚡ BLOX FRUITS HUB"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.TextSize = 18
Title.Font = Enum.Font.GothamBold
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = TitleBar

local CloseBtn = Instance.new("TextButton")
CloseBtn.Size = UDim2.new(0, 30, 0, 30)
CloseBtn.Position = UDim2.new(1, -35, 0, 5)
CloseBtn.BackgroundTransparency = 1
CloseBtn.Text = "✕"
CloseBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseBtn.TextSize = 18
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.Parent = TitleBar
CloseBtn.MouseButton1Click:Connect(function()
    ScreenGui:Destroy()
    CONFIG.AutoFarm = false
    CONFIG.AutoBoss = false
    CONFIG.AutoFruit = false
    ToggleFastAttack(false)
    ToggleNoclip(false)
end)

-- Scrolling frame para botões
local ScrollFrame = Instance.new("ScrollingFrame")
ScrollFrame.Size = UDim2.new(1, -20, 1, -50)
ScrollFrame.Position = UDim2.new(0, 10, 0, 45)
ScrollFrame.BackgroundTransparency = 1
ScrollFrame.ScrollBarThickness = 4
ScrollFrame.ScrollBarImageColor3 = Color3.fromRGB(180, 0, 0)
ScrollFrame.CanvasSize = UDim2.new(0, 0, 0, 600)
ScrollFrame.Parent = MainFrame

local UIListLayout = Instance.new("UIListLayout")
UIListLayout.Padding = UDim.new(0, 8)
UIListLayout.Parent = ScrollFrame

local function CreateToggle(text, configKey, callback)
    local Frame = Instance.new("Frame")
    Frame.Size = UDim2.new(1, 0, 0, 40)
    Frame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    Frame.BorderSizePixel = 0
    Frame.Parent = ScrollFrame
    
    local Corner = Instance.new("UICorner")
    Corner.CornerRadius = UDim.new(0, 6)
    Corner.Parent = Frame
    
    local Stroke = Instance.new("UIStroke")
    Stroke.Color = Color3.fromRGB(100, 0, 0)
    Stroke.Thickness = 1
    Stroke.Parent = Frame
    
    local Label = Instance.new("TextLabel")
    Label.Size = UDim2.new(1, -60, 1, 0)
    Label.Position = UDim2.new(0, 15, 0, 0)
    Label.BackgroundTransparency = 1
    Label.Text = text
    Label.TextColor3 = Color3.fromRGB(255, 255, 255)
    Label.TextSize = 14
    Label.Font = Enum.Font.GothamMedium
    Label.TextXAlignment = Enum.TextXAlignment.Left
    Label.Parent = Frame
    
    local ToggleBtn = Instance.new("TextButton")
    ToggleBtn.Size = UDim2.new(0, 40, 0, 24)
    ToggleBtn.Position = UDim2.new(1, -50, 0.5, -12)
    ToggleBtn.BackgroundColor3 = CONFIG[configKey] and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(60, 60, 60)
    ToggleBtn.BorderSizePixel = 0
    ToggleBtn.Text = ""
    ToggleBtn.Parent = Frame
    
    local ToggleCorner = Instance.new("UICorner")
    ToggleCorner.CornerRadius = UDim.new(0, 12)
    ToggleCorner.Parent = ToggleBtn
    
    local ToggleCircle = Instance.new("Frame")
    ToggleCircle.Size = UDim2.new(0, 20, 0, 20)
    ToggleCircle.Position = CONFIG[configKey] and UDim2.new(1, -22, 0, 2) or UDim2.new(0, 2, 0, 2)
    ToggleCircle.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    ToggleCircle.BorderSizePixel = 0
    ToggleCircle.Parent = ToggleBtn
    
    local CircleCorner = Instance.new("UICorner")
    CircleCorner.CornerRadius = UDim.new(1, 0)
    CircleCorner.Parent = ToggleCircle
    
    ToggleBtn.MouseButton1Click:Connect(function()
        CONFIG[configKey] = not CONFIG[configKey]
        local targetPos = CONFIG[configKey] and UDim2.new(1, -22, 0, 2) or UDim2.new(0, 2, 0, 2)
        local targetColor = CONFIG[configKey] and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(60, 60, 60)
        TweenService:Create(ToggleCircle, TweenInfo.new(0.2), {Position = targetPos}):Play()
        TweenService:Create(ToggleBtn, TweenInfo.new(0.2), {BackgroundColor3 = targetColor}):Play()
        if callback then callback(CONFIG[configKey]) end
    end)
end

local function CreateButton(text, callback)
    local Btn = Instance.new("TextButton")
    Btn.Size = UDim2.new(1, 0, 0, 40)
    Btn.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    Btn.BorderSizePixel = 0
    Btn.Text = text
    Btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    Btn.TextSize = 14
    Btn.Font = Enum.Font.GothamMedium
    Btn.Parent = ScrollFrame
    
    local Corner = Instance.new("UICorner")
    Corner.CornerRadius = UDim.new(0, 6)
    Corner.Parent = Btn
    
    local Stroke = Instance.new("UIStroke")
    Stroke.Color = Color3.fromRGB(100, 0, 0)
    Stroke.Thickness = 1
    Stroke.Parent = Btn
    
    Btn.MouseButton1Click:Connect(callback)
    return Btn
end

local function CreateSlider(text, min, max, default, configKey, callback)
    local Frame = Instance.new("Frame")
    Frame.Size = UDim2.new(1, 0, 0, 50)
    Frame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    Frame.BorderSizePixel = 0
    Frame.Parent = ScrollFrame
    
    local Corner = Instance.new("UICorner")
    Corner.CornerRadius = UDim.new(0, 6)
    Corner.Parent = Frame
    
    local Label = Instance.new("TextLabel")
    Label.Size = UDim2.new(1, -15, 0, 25)
    Label.Position = UDim2.new(0, 15, 0, 0)
    Label.BackgroundTransparency = 1
    Label.Text = text .. ": " .. default
    Label.TextColor3 = Color3.fromRGB(255, 255, 255)
    Label.TextSize = 14
    Label.Font = Enum.Font.GothamMedium
    Label.TextXAlignment = Enum.TextXAlignment.Left
    Label.Parent = Frame
    
    local SliderBack = Instance.new("Frame")
    SliderBack.Size = UDim2.new(1, -30, 0, 6)
    SliderBack.Position = UDim2.new(0, 15, 0, 35)
    SliderBack.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
    SliderBack.BorderSizePixel = 0
    SliderBack.Parent = Frame
    
    local BackCorner = Instance.new("UICorner")
    BackCorner.CornerRadius = UDim.new(1, 0)
    BackCorner.Parent = SliderBack
    
    local SliderFill = Instance.new("Frame")
    SliderFill.Size = UDim2.new((default - min) / (max - min), 1, 0)
    SliderFill.BackgroundColor3 = Color3.fromRGB(180, 0, 0)
    SliderFill.BorderSizePixel = 0
    SliderFill.Parent = SliderBack
    
    local FillCorner = Instance.new("UICorner")
    FillCorner.CornerRadius = UDim.new(1, 0)
    FillCorner.Parent = SliderFill
    
    local dragging = false
    SliderBack.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = true
        end
    end)
    
    SliderBack.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = false
        end
    end)
    
    RunService.RenderStepped:Connect(function()
        if dragging then
            local mouse = LocalPlayer:GetMouse()
            local relX = math.clamp((mouse.X - SliderBack.AbsolutePosition.X) / SliderBack.AbsoluteSize.X, 0, 1)
            local value = math.floor(min + (max - min) * relX)
            CONFIG[configKey] = value
            Label.Text = text .. ": " .. value
            SliderFill.Size = UDim2.new(relX, 0, 1, 0)
            if callback then callback(value) end
        end
    end)
end

-- ========== CRIAR UI ==========
CreateToggle("🌾 Auto Farm Level", "AutoFarm", function(state)
    if state then AutoFarm() else if FarmThread then task.cancel(FarmThread) end end
end)

CreateToggle("👑 Auto Boss Farm", "AutoBoss", function(state)
    if state then AutoBoss() else if BossThread then task.cancel(BossThread) end end
end)

CreateToggle("🍎 Auto Coletar Frutas", "AutoFruit", function(state)
    if state then AutoFruit() else if FruitThread then task.cancel(FruitThread) end end
end)

CreateToggle("⚔️ Fast Attack", "FastAttack", ToggleFastAttack)
CreateToggle("👻 NoClip", "NoClip", ToggleNoclip)
CreateToggle("📦 Bring Mobs", "BringMobs")

CreateSlider("WalkSpeed", 16, 100, CONFIG.WalkSpeed, "WalkSpeed", function(v)
    Humanoid.WalkSpeed = v
end)

CreateSlider("JumpPower", 50, 200, CONFIG.JumpPower, "JumpPower", function(v)
    Humanoid.JumpPower = v
end)

CreateSlider("Farm Distance", 10, 50, CONFIG.FarmDistance, "FarmDistance")

CreateButton("🔄 Rejoin Server", function()
    game:GetService("TeleportService"):Teleport(game.PlaceId, LocalPlayer)
end)

CreateButton("📋 Copy Discord Invite", function()
    setclipboard("https://discord.gg/seu-servidor")
end)

-- ========== CHARACTER RESPAWN ==========
LocalPlayer.CharacterAdded:Connect(function(char)
    Character = char
    Humanoid = char:WaitForChild("Humanoid")
    RootPart = char:WaitForChild("HumanoidRootPart")
    Humanoid.WalkSpeed = CONFIG.WalkSpeed
    Humanoid.JumpPower = CONFIG.JumpPower
    if CONFIG.NoClip then ToggleNoclip(true) end
end)

-- ========== INICIAL ==========
Humanoid.WalkSpeed = CONFIG.WalkSpeed
Humanoid.JumpPower = CONFIG.JumpPower

print("⚡ Blox Fruits Hub carregado! Atualize os remotes/paths semanalmente.")
