local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local TeleportService = game:GetService("TeleportService")
local GuiService = game:GetService("GuiService")
local StarterGui = game:GetService("StarterGui")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local VirtualUser = game:GetService("VirtualUser")
local Workspace = game:GetService("Workspace")
local Debris = game:GetService("Debris")

local player = Players.LocalPlayer
local camera = workspace.CurrentCamera
local PlayerGui = player:WaitForChild("PlayerGui")

if _G.ScriptRunning then return end
_G.ScriptRunning = true

local function releaseScriptLock()
    _G.ScriptRunning = nil
end

local TARGET_PLACE_ID = 80692223709267
local isRejoining = false
local isBypassing243 = false

local DEFAULT_SETTINGS = {
    FLY_SPEED = 40,
    CHECKPOINT_FOLDER = Workspace:FindFirstChild("Checkpoints")
}

local function getCheckpointFolder()
    if DEFAULT_SETTINGS.CHECKPOINT_FOLDER and DEFAULT_SETTINGS.CHECKPOINT_FOLDER.Parent then
        return DEFAULT_SETTINGS.CHECKPOINT_FOLDER
    end
    local found = Workspace:FindFirstChild("Checkpoints")
    if found then
        DEFAULT_SETTINGS.CHECKPOINT_FOLDER = found
        return found
    end
    return nil
end

task.spawn(function()
    pcall(function()
        if not DEFAULT_SETTINGS.CHECKPOINT_FOLDER then
            local cp = Workspace:WaitForChild("Checkpoints", 15)
            if cp then
                DEFAULT_SETTINGS.CHECKPOINT_FOLDER = cp
            end
        end
    end)
end)

local currentFlySpeed = DEFAULT_SETTINGS.FLY_SPEED
local running, wasRunningBeforeDeath = false, false
local espEnabled, playerEspEnabled, playerHighlightEnabled, afkModeEnabled = true, false, false, false
local autoRebirthEnabled, antiAfkEnabled, freeCamEnabled = true, true, false
local stage251ReachedTime, lastJumpTime, protectionConnection, currentTargetPart, farmingTask = 0, tick(), nil, nil, nil
local farmEpoch = 0
local freeCamPos, freeCamYaw, freeCamPitch, freeCamSpeed, freeCamSens = Vector3.new(), 0, 0, 50, 0.0125
local savedWalkSpeed, savedJumpPower = 16, 50
local afkStartTime, afkStartStage, stagesGained, lastNotifiedMilestone = 0, 0, 0, -1

local onFarmStateChanged

local function sendNotification(title, text)
    pcall(function()
        StarterGui:SetCore("SendNotification", {Title = title, Text = text, Duration = 4})
    end)
end

local function triggerRebirth()
    pcall(function()
        local r = ReplicatedStorage:FindFirstChild("MainRemote")
        if r then r:FireServer({Request = "RequestRebirth"}) end
    end)
end

local function autoRejoin()
    if game.PlaceId ~= TARGET_PLACE_ID or isRejoining then return end
    isRejoining = true
    local wasFarming = running or wasRunningBeforeDeath
    releaseScriptLock()
    if queue_on_teleport then
        pcall(function()
            queue_on_teleport([[
                if game.PlaceId == 80692223709267 then
                    _G.IsAutoRejoin = true
                    _G.WasFarmingBeforeRejoin = ]] .. tostring(wasFarming) .. [[
                    repeat task.wait() until game:IsLoaded()
                    local p = game:GetService("Players").LocalPlayer
                    if not p.Character then p.CharacterAdded:Wait() end
                    repeat task.wait() until p and p:FindFirstChild("PlayerGui")
                    loadstring(game:HttpGet("https://raw.githubusercontent.com/vovanxuat12345-tech/Obby-for-ugc-AFK-OR-PLAY-/refs/heads/main/README.md?t=" .. os.time()))()
                end
            ]])
        end)
    end
    task.wait(0.5)
    task.spawn(function()
        pcall(function()
            if #Players:GetPlayers() <= 1 then
                TeleportService:Teleport(TARGET_PLACE_ID, player)
            else
                TeleportService:TeleportToPlaceInstance(TARGET_PLACE_ID, game.JobId, player)
            end
        end)
    end)
    task.delay(12, function()
        pcall(function()
            if isRejoining and game.PlaceId == TARGET_PLACE_ID then
                TeleportService:Teleport(TARGET_PLACE_ID, player)
            end
        end)
    end)
end

GuiService.ErrorMessageChanged:Connect(function()
    if game.PlaceId == TARGET_PLACE_ID then autoRejoin() end
end)
pcall(function()
    game:GetService("CoreGui").RobloxPromptGui.promptOverlay.ChildAdded:Connect(function(c)
        if c.Name == "ErrorPrompt" and game.PlaceId == TARGET_PLACE_ID then autoRejoin() end
    end)
end)
TeleportService.TeleportInitFailed:Connect(function()
    if game.PlaceId == TARGET_PLACE_ID then
        isRejoining = false
        task.wait(1)
        autoRejoin()
    end
end)

-- ==========================================
-- SHADER V15 - GOLDEN HOUR (TOGGLEABLE)
-- ==========================================
local shaderEnabled = false
local V15_PREFIX = "V15_GH_"
local V15_STATE_KEY = "__V15_GOLDEN_HOUR_STATE"
local v15State = nil

local function v15SafeSet(object, property, value)
    return pcall(function()
        object[property] = value
    end)
end

local function v15SafeTween(object, properties, duration)
    local ok, tween = pcall(function()
        return TweenService:Create(
            object,
            TweenInfo.new(duration or 1.0, Enum.EasingStyle.Quad, Enum.EasingDirection.Out),
            properties
        )
    end)
    if ok and tween then
        tween:Play()
        return tween
    end
    for property, value in pairs(properties) do
        v15SafeSet(object, property, value)
    end
    return nil
end

local function v15IsCharacterToolOrAccessory(part)
    local ancestor = part.Parent
    while ancestor and ancestor ~= workspace do
        if ancestor:IsA("Tool") or ancestor:IsA("Accessory") then
            return true
        end
        if ancestor:IsA("Model") and ancestor:FindFirstChildOfClass("Humanoid") then
            return true
        end
        ancestor = ancestor.Parent
    end
    return false
end

local function v15MaterialMultiplier(material)
    if material == Enum.Material.Metal
        or material == Enum.Material.DiamondPlate
        or material == Enum.Material.CorrodedMetal
        or material == Enum.Material.Foil then
        return 0.75
    elseif material == Enum.Material.Concrete
        or material == Enum.Material.Asphalt
        or material == Enum.Material.Slate
        or material == Enum.Material.Brick
        or material == Enum.Material.Cobblestone then
        return 0.85
    elseif material == Enum.Material.SmoothPlastic
        or material == Enum.Material.Plastic then
        return 1.0
    elseif material == Enum.Material.Neon then
        return 0.35
    elseif material == Enum.Material.Glass
        or material == Enum.Material.Ice then
        return 0.5
    elseif material == Enum.Material.Grass
        or material == Enum.Material.Ground
        or material == Enum.Material.Sand
        or material == Enum.Material.Rock
        or material == Enum.Material.LeafyGrass
        or material == Enum.Material.Mud then
        return 0.25
    end
    return 0.65
end

local function disableShader()
    if _G[V15_STATE_KEY] and type(_G[V15_STATE_KEY].Cleanup) == "function" then
        pcall(_G[V15_STATE_KEY].Cleanup, true)
        _G[V15_STATE_KEY] = nil
    end
    if v15State and type(v15State.Cleanup) == "function" then
        pcall(v15State.Cleanup, true)
    end
    v15State = nil

    for _, child in ipairs(game:GetService("Lighting"):GetChildren()) do
        if string.sub(child.Name, 1, #V15_PREFIX) == V15_PREFIX then
            pcall(function() child:Destroy() end)
        end
    end
end

local function enableShader()
    disableShader()

    local Lighting = game:GetService("Lighting")
    local state = {
        connections = {},
        originalLighting = {},
        originalEffects = {},
        originalAtmospheres = {},
        originalReflectance = {},
        ownedEffects = {},
        alive = true,
    }
    v15State = state
    _G[V15_STATE_KEY] = state

    function state.Cleanup(restoreOriginal)
        if not state.alive then return end
        state.alive = false

        for _, connection in ipairs(state.connections) do
            pcall(function() connection:Disconnect() end)
        end
        state.connections = {}

        if restoreOriginal then
            for property, value in pairs(state.originalLighting) do
                v15SafeSet(Lighting, property, value)
            end
            for effect, enabled in pairs(state.originalEffects) do
                if effect and effect.Parent then v15SafeSet(effect, "Enabled", enabled) end
            end
            for effect, properties in pairs(state.originalAtmospheres) do
                if effect and effect.Parent then
                    for property, value in pairs(properties) do
                        v15SafeSet(effect, property, value)
                    end
                end
            end
            for part, reflectance in pairs(state.originalReflectance) do
                if part and part.Parent then v15SafeSet(part, "Reflectance", reflectance) end
            end
        end

        for _, effect in ipairs(state.ownedEffects) do
            if effect and effect.Parent then pcall(function() effect:Destroy() end) end
        end
        state.ownedEffects = {}
    end

    local lightingProperties = {
        "Brightness", "ClockTime", "ExposureCompensation",
        "Ambient", "OutdoorAmbient", "ColorShift_Top", "ColorShift_Bottom",
        "EnvironmentDiffuseScale", "EnvironmentSpecularScale",
        "GlobalShadows", "ShadowSoftness", "FogColor", "FogStart", "FogEnd",
    }
    for _, property in ipairs(lightingProperties) do
        local ok, value = pcall(function() return Lighting[property] end)
        if ok then state.originalLighting[property] = value end
    end

    for _, effect in ipairs(Lighting:GetChildren()) do
        if effect:IsA("BloomEffect") then
            state.originalEffects[effect] = effect.Enabled
            v15SafeSet(effect, "Enabled", false)
        elseif effect:IsA("Atmosphere") then
            state.originalAtmospheres[effect] = {
                Color = effect.Color,
                Decay = effect.Decay,
                Density = effect.Density,
                Haze = effect.Haze,
                Glare = effect.Glare,
                Offset = effect.Offset,
            }
        elseif effect:IsA("ColorCorrectionEffect")
            or effect:IsA("SunRaysEffect")
            or effect:IsA("DepthOfFieldEffect") then
            state.originalEffects[effect] = effect.Enabled
        end
    end

    local function getOrCreateEffect(className, shortName)
        local name = V15_PREFIX .. shortName
        local found = Lighting:FindFirstChild(name)
        if found and not found:IsA(className) then
            found:Destroy()
            found = nil
        end
        if not found then
            found = Instance.new(className)
            found.Name = name
            found.Parent = Lighting
            state.ownedEffects[#state.ownedEffects + 1] = found
        end
        return found
    end

    local Atmosphere = getOrCreateEffect("Atmosphere", "Atmosphere")
    local ColorGrade = getOrCreateEffect("ColorCorrectionEffect", "ColorGrade")
    local SunRays = getOrCreateEffect("SunRaysEffect", "SunRays")

    v15SafeSet(Lighting, "GlobalShadows", true)
    v15SafeSet(Lighting, "ShadowSoftness", 0.08)
    v15SafeTween(Lighting, {
        ClockTime = 17.2,
        Brightness = 2.35,
        ExposureCompensation = -0.08,
        Ambient = Color3.fromRGB(82, 67, 61),
        OutdoorAmbient = Color3.fromRGB(166, 124, 88),
        ColorShift_Top = Color3.fromRGB(255, 224, 183),
        ColorShift_Bottom = Color3.fromRGB(238, 169, 116),
        EnvironmentDiffuseScale = 1.0,
        EnvironmentSpecularScale = 1.0,
    }, 1.2)

    v15SafeSet(Atmosphere, "Color", Color3.fromRGB(255, 195, 139))
    v15SafeSet(Atmosphere, "Decay", Color3.fromRGB(139, 82, 59))
    v15SafeSet(Atmosphere, "Density", math.clamp(0.27 * 1.28, 0, 1))
    v15SafeSet(Atmosphere, "Haze", math.clamp(1.65 * 1.28, 0, 10))
    v15SafeSet(Atmosphere, "Glare", 1.05)
    v15SafeSet(Atmosphere, "Offset", 0.05)

    v15SafeSet(ColorGrade, "Enabled", true)
    v15SafeTween(ColorGrade, {
        Saturation = 0.14,
        Contrast = math.clamp(0.20 * 2.00, -1, 1),
        Brightness = 0.005,
        TintColor = Color3.fromRGB(255, 235, 207),
    }, 1.0)

    v15SafeSet(SunRays, "Enabled", true)
    v15SafeTween(SunRays, {
        Intensity = math.clamp(0.48 * 2.00, 0, 0.75),
        Spread = 0.88,
    }, 1.0)

    for _, effect in ipairs(Lighting:GetChildren()) do
        if effect:IsA("DepthOfFieldEffect") then
            state.originalEffects[effect] = state.originalEffects[effect]
                or effect.Enabled
            v15SafeSet(effect, "Enabled", false)
        end
    end

    local BLOCK_GLOSS = 0.20
    local MIN_TOP_AREA = 2.0

    local function applyBlockGloss(instance)
        if not state.alive or not instance:IsA("BasePart") then return end
        if instance.Transparency >= 0.95 then return end
        if v15IsCharacterToolOrAccessory(instance) then return end
        if instance.Size.X * instance.Size.Z < MIN_TOP_AREA then return end
        if instance.CFrame.UpVector.Y < 0.65 then return end

        if state.originalReflectance[instance] == nil then
            state.originalReflectance[instance] = instance.Reflectance
        end

        local original = state.originalReflectance[instance]
        local target = BLOCK_GLOSS * v15MaterialMultiplier(instance.Material)
        v15SafeSet(instance, "Reflectance", math.clamp(math.max(original, target), 0, 1))
    end

    task.spawn(function()
        local descendants = workspace:GetDescendants()
        for index, instance in ipairs(descendants) do
            if not state.alive then return end
            if instance:IsA("BasePart") then
                applyBlockGloss(instance)
            end
            if index % 250 == 0 then task.wait() end
        end
    end)

    state.connections[#state.connections + 1] = workspace.DescendantAdded:Connect(function(instance)
        if instance:IsA("BasePart") then
            task.defer(applyBlockGloss, instance)
        end
    end)
end

local function lockPlayerCharacter(lock)
    pcall(function()
        local char = player.Character
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        if hum then
            if lock then
                savedWalkSpeed, savedJumpPower = hum.WalkSpeed > 0 and hum.WalkSpeed or 16, hum.JumpPower > 0 and hum.JumpPower or 50
                hum.WalkSpeed, hum.JumpPower, hum.JumpHeight = 0, 0, 0
            else
                hum.WalkSpeed, hum.JumpPower, hum.JumpHeight = savedWalkSpeed, savedJumpPower, savedJumpPower
            end
        end
    end)
end

local espParent = pcall(function() return game:GetService("CoreGui") end) and game:GetService("CoreGui") or PlayerGui
local espGui = espParent:FindFirstChild("Classic_Stage_ESP") or Instance.new("ScreenGui", espParent)
espGui.Name = "Classic_Stage_ESP"
espGui:ClearAllChildren()
local activeESP, activePlayerESP = {}, {}

local function safeNewLine()
    local ok, line = pcall(function() return Drawing.new("Line") end)
    if ok and line then
        pcall(function()
            line.Color = Color3.fromRGB(255, 0, 0)
            line.Thickness = 0.5
            line.Transparency = 1
            line.Visible = false
        end)
        return line
    end
    return nil
end

local function createClassicESP(part)
    if not part or not part:IsA("BasePart") or activeESP[part] then return end
    pcall(function()
        local bgui = Instance.new("BillboardGui", espGui)
        bgui.Name = "ESP_Text_" .. part.Name
        bgui.Adornee = part
        bgui.Size = UDim2.new(0, 80, 0, 20)
        bgui.AlwaysOnTop = true
        bgui.ExtentsOffset = Vector3.new(0, 1.8, 0)

        local txt = Instance.new("TextLabel", bgui)
        txt.Size = UDim2.new(1, 0, 1, 0)
        txt.BackgroundTransparency = 0.4
        txt.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
        txt.Text = "Stage " .. part.Name
        txt.TextColor3 = Color3.fromRGB(255, 50, 50)
        txt.Font = Enum.Font.SourceSansBold
        txt.TextSize = 11
        Instance.new("UICorner", txt).CornerRadius = UDim.new(0, 3)

        local hl = Instance.new("Highlight", espGui)
        hl.Name = "ESP_HL_" .. part.Name
        hl.Adornee = part
        hl.FillColor = Color3.fromRGB(255, 0, 0)
        hl.FillTransparency = 0.5
        hl.OutlineColor = Color3.fromRGB(255, 255, 255)
        hl.OutlineTransparency = 0
        hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop

        activeESP[part] = {Text = bgui, Label = txt, Highlight = hl, Line2D = safeNewLine()}
    end)
end

local function removeClassicESP(part)
    if activeESP[part] then
        if activeESP[part].Text then pcall(function() activeESP[part].Text:Destroy() end) end
        if activeESP[part].Highlight then pcall(function() activeESP[part].Highlight:Destroy() end) end
        if activeESP[part].Line2D then pcall(function() activeESP[part].Line2D:Remove() end) end
        activeESP[part] = nil
    end
end

local function createPlayerESP(otherPlayer)
    if not otherPlayer or otherPlayer == player or activePlayerESP[otherPlayer] then return end
    pcall(function()
        local line2d = safeNewLine()
        if line2d then pcall(function() line2d.Color = Color3.fromRGB(0, 150, 255) end) end

        local bgui = Instance.new("BillboardGui", espGui)
        bgui.Name = "P_ESP_" .. otherPlayer.Name
        bgui.Size = UDim2.new(0, 100, 0, 20)
        bgui.AlwaysOnTop = true
        bgui.ExtentsOffset = Vector3.new(0, 2.5, 0)

        local txt = Instance.new("TextLabel", bgui)
        txt.Size = UDim2.new(1, 0, 1, 0)
        txt.BackgroundTransparency = 0.5
        txt.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
        txt.Text = otherPlayer.DisplayName
        txt.TextColor3 = Color3.fromRGB(0, 180, 255)
        txt.Font = Enum.Font.SourceSansBold
        txt.TextSize = 11
        Instance.new("UICorner", txt).CornerRadius = UDim.new(0, 3)

        activePlayerESP[otherPlayer] = {Line2D = line2d, Billboard = bgui, TextLabel = txt}
    end)
end

local function removePlayerESP(otherPlayer)
    if activePlayerESP[otherPlayer] then
        if activePlayerESP[otherPlayer].Line2D then pcall(function() activePlayerESP[otherPlayer].Line2D:Remove() end) end
        if activePlayerESP[otherPlayer].Billboard then pcall(function() activePlayerESP[otherPlayer].Billboard:Destroy() end) end
        activePlayerESP[otherPlayer] = nil
    end
end

local playerHLObj = nil
local function updatePlayerHighlight()
    pcall(function()
        local char = player.Character
        if not playerHighlightEnabled or not char or afkModeEnabled then
            if playerHLObj then playerHLObj:Destroy(); playerHLObj = nil end
            return
        end
        if not playerHLObj or playerHLObj.Parent ~= espGui then
            if playerHLObj then playerHLObj:Destroy() end
            playerHLObj = Instance.new("Highlight", espGui)
            playerHLObj.Name = "Player_Self_Outline"
            playerHLObj.Adornee = char
            playerHLObj.FillTransparency = 1
            playerHLObj.OutlineColor = Color3.fromRGB(255, 0, 0)
            playerHLObj.OutlineTransparency = 0
            playerHLObj.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
        end
    end)
end

-- ==========================================
-- CHỮ RAINBOW TRÊN MÀN HÌNH (DRAWING - KHÔNG PHẢI UI)
-- ==========================================
local rainbowDrawingText = nil
do
    local ok, txt = pcall(function() return Drawing.new("Text") end)
    if ok and txt then
        rainbowDrawingText = txt
        pcall(function()
            txt.Text = "Tiktok :Chiendo_not_chiendo"
            txt.Size = 16
            txt.Center = true
            txt.Outline = true
            txt.OutlineColor = Color3.fromRGB(0, 0, 0)
            txt.Visible = true
        end)
    end
end

local isRightDragging = false
UserInputService.InputBegan:Connect(function(input)
    if freeCamEnabled and input.UserInputType == Enum.UserInputType.MouseButton2 then
        isRightDragging = true
    end
end)
UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton2 then
        isRightDragging = false
    end
end)
UserInputService.InputChanged:Connect(function(input)
    if not freeCamEnabled then return end
    local vp = (workspace.CurrentCamera and workspace.CurrentCamera.ViewportSize) or Vector2.new(1280, 720)
    if input.UserInputType == Enum.UserInputType.MouseMovement and isRightDragging then
        local delta = input.Delta
        freeCamYaw = freeCamYaw - (delta.X * freeCamSens)
        freeCamPitch = math.clamp(freeCamPitch - (delta.Y * freeCamSens), math.rad(-80), math.rad(80))
    elseif input.UserInputType == Enum.UserInputType.Touch and input.Position.X >= (vp.X / 2) then
        local delta = input.Delta
        freeCamYaw = freeCamYaw - (delta.X * freeCamSens)
        freeCamPitch = math.clamp(freeCamPitch - (delta.Y * freeCamSens), math.rad(-80), math.rad(80))
    end
end)

RunService.RenderStepped:Connect(function(dt)
    pcall(function()
        camera = workspace.CurrentCamera or camera
        updatePlayerHighlight()

        if rainbowDrawingText then
            pcall(function()
                local vp = (camera and camera.ViewportSize) or Vector2.new(1280, 720)
                local hue = (tick() * 0.25) % 1
                rainbowDrawingText.Position = Vector2.new(vp.X * 0.5, 62)
                rainbowDrawingText.Color = Color3.fromHSV(hue, 1, 1)
                rainbowDrawingText.Visible = true
            end)
        end

        if freeCamEnabled then
            camera.CameraType = Enum.CameraType.Scriptable
            local camRot = CFrame.Angles(0, freeCamYaw, 0) * CFrame.Angles(freeCamPitch, 0, 0)
            local moveVector = Vector3.new()
            pcall(function()
                moveVector = require(player.PlayerScripts:WaitForChild("PlayerModule")):GetControls():GetMoveVector()
            end)
            if moveVector.Magnitude > 0 then
                freeCamPos = freeCamPos + (camRot:VectorToWorldSpace(Vector3.new(moveVector.X, 0, moveVector.Z)) * freeCamSpeed * dt)
            end
            pcall(function()
                local hum = player.Character and player.Character:FindFirstChildOfClass("Humanoid")
                if hum and hum.WalkSpeed ~= 0 then hum.WalkSpeed = 0 end
            end)
            camera.CFrame = CFrame.new(freeCamPos) * camRot
        else
            if camera.CameraType == Enum.CameraType.Scriptable and not afkModeEnabled then
                camera.CameraType = Enum.CameraType.Custom
            end
        end

        local hrp = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
        local cpFolder = getCheckpointFolder()
        if not espEnabled or afkModeEnabled then
            for part in pairs(activeESP) do removeClassicESP(part) end
        elseif hrp and cpFolder then
            local closestStageNum, minDist = -1, math.huge
            for _, cp in pairs(cpFolder:GetChildren()) do
                local stageNum = tonumber(cp.Name)
                if stageNum and cp:IsA("BasePart") then
                    local d = (hrp.Position - cp.Position).Magnitude
                    if d < minDist then minDist = d; closestStageNum = stageNum end
                end
            end
            local validTargets = {}
            if currentTargetPart and currentTargetPart:IsA("BasePart") then
                validTargets[currentTargetPart] = true
                local num = tonumber(currentTargetPart.Name)
                local nextPart = num and cpFolder:FindFirstChild(tostring(num + 1))
                if nextPart then validTargets[nextPart] = true end
            else
                local t1, t2 = cpFolder:FindFirstChild(tostring(closestStageNum + 1)), cpFolder:FindFirstChild(tostring(closestStageNum + 2))
                if t1 then validTargets[t1] = true end
                if t2 then validTargets[t2] = true end
            end
            for part in pairs(activeESP) do
                if not validTargets[part] then removeClassicESP(part) end
            end
            for part in pairs(validTargets) do
                if not activeESP[part] then createClassicESP(part) end
                local data = activeESP[part]
                if data then
                    local basePos = freeCamEnabled and freeCamPos or hrp.Position
                    if data.Label then
                        data.Label.Text = "Stage " .. part.Name .. " [" .. math.floor((basePos - part.Position).Magnitude) .. "m]"
                    end
                    if data.Line2D then
                        pcall(function()
                            local fromV = freeCamEnabled and Vector2.new(camera.ViewportSize.X/2, camera.ViewportSize.Y/2) or Vector2.new(camera:WorldToViewportPoint((player.Character:FindFirstChild("Head") or hrp).Position).X, camera:WorldToViewportPoint((player.Character:FindFirstChild("Head") or hrp).Position).Y)
                            local p2 = camera:WorldToViewportPoint(part.Position)
                            local toV = Vector2.new(p2.X, p2.Y)
                            if p2.Z < 0 then
                                toV = Vector2.new(camera.ViewportSize.X/2, camera.ViewportSize.Y/2) - (toV - Vector2.new(camera.ViewportSize.X/2, camera.ViewportSize.Y/2)).Unit * 1000
                            end
                            data.Line2D.From, data.Line2D.To, data.Line2D.Visible = fromV, toV, true
                        end)
                    end
                end
            end
        end

        if not playerEspEnabled or afkModeEnabled then
            for p in pairs(activePlayerESP) do removePlayerESP(p) end
        else
            for _, op in pairs(Players:GetPlayers()) do
                if op ~= player then
                    local oChar = op.Character
                    local oHrp = oChar and oChar:FindFirstChild("HumanoidRootPart")
                    if oHrp then
                        if not activePlayerESP[op] then createPlayerESP(op) end
                        local pData = activePlayerESP[op]
                        if pData then
                            if pData.Billboard then pData.Billboard.Adornee = oHrp end
                            local basePos = freeCamEnabled and freeCamPos or (hrp and hrp.Position or Vector3.new())
                            if pData.TextLabel then
                                pData.TextLabel.Text = op.DisplayName .. " [" .. math.floor((basePos - oHrp.Position).Magnitude) .. "m]"
                            end
                            if pData.Line2D then
                                pcall(function()
                                    local fromV = freeCamEnabled and Vector2.new(camera.ViewportSize.X/2, camera.ViewportSize.Y/2) or Vector2.new(camera:WorldToViewportPoint((player.Character:FindFirstChild("Head") or hrp).Position).X, camera:WorldToViewportPoint((player.Character:FindFirstChild("Head") or hrp).Position).Y)
                                    local p2 = camera:WorldToViewportPoint(oHrp.Position)
                                    local toV = Vector2.new(p2.X, p2.Y)
                                    if p2.Z < 0 then
                                        toV = Vector2.new(camera.ViewportSize.X/2, camera.ViewportSize.Y/2) - (toV - Vector2.new(camera.ViewportSize.X/2, camera.ViewportSize.Y/2)).Unit * 1000
                                    end
                                    pData.Line2D.From, pData.Line2D.To, pData.Line2D.Visible = fromV, toV, true
                                end)
                            end
                        end
                    else
                        removePlayerESP(op)
                    end
                end
            end
        end
    end)
end)

local afkGui = Instance.new("ScreenGui", PlayerGui)
afkGui.Name = "AFK_FullScreen_Saver"
afkGui.ResetOnSpawn = false
afkGui.DisplayOrder = 998
afkGui.IgnoreGuiInset = true

local afkScreen = Instance.new("Frame", afkGui)
afkScreen.Size = UDim2.new(1, 0, 1, 0)
afkScreen.BackgroundColor3 = Color3.fromRGB(5, 5, 5)
afkScreen.BorderSizePixel = 0
afkScreen.Visible = false

local card = Instance.new("Frame", afkScreen)
card.Size = UDim2.new(0, 280, 0, 190)
card.Position = UDim2.new(0.5, -140, 0.5, -95)
card.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
card.BorderSizePixel = 0
Instance.new("UICorner", card)
Instance.new("UIStroke", card).Color = Color3.fromRGB(255, 0, 0)

local function createLbl(pos, col, txt)
    local lb = Instance.new("TextLabel", card)
    lb.Size = UDim2.new(1, -20, 0, 22)
    lb.Position = pos
    lb.BackgroundTransparency = 1
    lb.TextColor3 = col
    lb.Font = Enum.Font.GothamMedium
    lb.TextSize = 12
    lb.TextXAlignment = Enum.TextXAlignment.Left
    lb.Text = txt
    return lb
end

local cTitle = Instance.new("TextLabel", card)
cTitle.Size = UDim2.new(1, 0, 0, 30)
cTitle.Position = UDim2.new(0, 0, 0, 8)
cTitle.BackgroundTransparency = 1
cTitle.Text = "🌙 AFK DASHBOARD"
cTitle.TextColor3 = Color3.fromRGB(255, 60, 60)
cTitle.Font = Enum.Font.GothamBold
cTitle.TextSize = 14

local timeLb = createLbl(UDim2.new(0, 15, 0, 42), Color3.fromRGB(220, 220, 220), "⏱️ Time AFK: 00h 00m 00s")
local stageLb = createLbl(UDim2.new(0, 15, 0, 68), Color3.fromRGB(220, 220, 220), "📍 Current Stage: 0")
local gainedLb = createLbl(UDim2.new(0, 15, 0, 94), Color3.fromRGB(0, 255, 120), "📈 Stages Farmed: +0")
local scoreLb = createLbl(UDim2.new(0, 15, 0, 120), Color3.fromRGB(255, 200, 0), "🏆 Current Score: 0")

local exitAfkBtn = Instance.new("TextButton", card)
exitAfkBtn.Size = UDim2.new(1, -30, 0, 28)
exitAfkBtn.Position = UDim2.new(0, 15, 0, 150)
exitAfkBtn.BackgroundColor3 = Color3.fromRGB(255, 40, 40)
exitAfkBtn.Text = "EXIT AFK MODE"
exitAfkBtn.TextColor3 = Color3.new(1, 1, 1)
exitAfkBtn.Font = Enum.Font.GothamBold
exitAfkBtn.TextSize = 11
Instance.new("UICorner", exitAfkBtn)

local function getCurrentStageNum()
    local hrp = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
    local cpFolder = getCheckpointFolder()
    if not hrp or not cpFolder then return 0 end
    local closest, minDist = 0, math.huge
    for _, cp in pairs(cpFolder:GetChildren()) do
        local n = tonumber(cp.Name)
        if n and cp:IsA("BasePart") then
            local d = (hrp.Position - cp.Position).Magnitude
            if d < minDist then minDist = d; closest = n end
        end
    end
    return closest
end

local function getLeaderstatScore()
    local ls = player:FindFirstChild("leaderstats")
    if ls then
        local obj = ls:FindFirstChild("Stage") or ls:FindFirstChild("Score") or ls:FindFirstChild("Points") or ls:FindFirstChild("UGC")
        if obj then return obj.Value end
    end
    return 0
end

local function setAfkMode(state)
    afkModeEnabled = state
    afkScreen.Visible = afkModeEnabled
    if afkModeEnabled then
        afkStartTime, afkStartStage, stagesGained = tick(), getCurrentStageNum(), 0
        pcall(function()
            settings():GetService("RenderSettings").QualityLevel = Enum.QualityLevel.Level01
            if set3drenderingenabled then set3drenderingenabled(false) end
        end)
    else
        pcall(function()
            settings():GetService("RenderSettings").QualityLevel = Enum.QualityLevel.Automatic
            if set3drenderingenabled then set3drenderingenabled(true) end
        end)
    end
    updatePlayerHighlight()
end

exitAfkBtn.MouseButton1Click:Connect(function() setAfkMode(false) end)

local function toggleProtection(state)
    if state then
        if not protectionConnection then
            protectionConnection = RunService.Stepped:Connect(function()
                pcall(function()
                    if running and player.Character then
                        local h = player.Character:FindFirstChildOfClass("Humanoid")
                        if h then
                            h.MaxHealth, h.Health = math.huge, math.huge
                            h:SetStateEnabled(Enum.HumanoidStateType.Dead, false)
                        end
                        for _, p in pairs(player.Character:GetDescendants()) do
                            if p:IsA("BasePart") then
                                p.CanCollide, p.AssemblyLinearVelocity, p.AssemblyAngularVelocity = false, Vector3.zero, Vector3.zero
                            end
                        end
                    end
                end)
            end)
        end
    else
        if protectionConnection then protectionConnection:Disconnect(); protectionConnection = nil end
    end
end

local function getHrp()
    local char = player.Character
    if not char then return nil end
    return char:FindFirstChild("HumanoidRootPart") or char:WaitForChild("HumanoidRootPart", 5)
end

local function handleStage243Bypass(target, myEpoch)
    if isBypassing243 then return end
    isBypassing243 = true
    local ok, err = pcall(function()
        local hrp = getHrp()
        if not hrp or not running or farmEpoch ~= myEpoch then return end
        local targetCF = target and (target.CFrame * CFrame.new(0, 1.5, 0)) or CFrame.new(1761, 776.5, -704.5)
        local startCF, dist = hrp.CFrame, (hrp.CFrame.Position - targetCF.Position).Magnitude
        local dur, startT = math.max(0.05, dist / currentFlySpeed), tick()
        local conn
        conn = RunService.RenderStepped:Connect(function()
            if not running or farmEpoch ~= myEpoch or not hrp or not hrp.Parent then
                if conn then conn:Disconnect() end
                return
            end
            local alpha = math.clamp((tick() - startT) / dur, 0, 1)
            hrp.CFrame = startCF:Lerp(targetCF, alpha)
            if alpha >= 1 then
                if conn then conn:Disconnect() end
            end
        end)
        while running and farmEpoch == myEpoch and (tick() - startT) < dur do task.wait() end
        if conn then conn:Disconnect() end
        if not running or farmEpoch ~= myEpoch then return end
        hrp.CFrame = targetCF
        if firetouchinterest and target and target:IsA("BasePart") then
            pcall(function()
                firetouchinterest(hrp, target, 0)
                task.wait(0.05)
                firetouchinterest(hrp, target, 1)
            end)
        end
        task.wait(0.2)
        local pos243 = hrp.Position
        local offCF = CFrame.new(pos243.X, pos243.Y, pos243.Z + 200)
        dur, startT = math.max(0.05, 200 / currentFlySpeed), tick()
        local connZ
        connZ = RunService.RenderStepped:Connect(function()
            if not running or farmEpoch ~= myEpoch or not hrp or not hrp.Parent then
                if connZ then connZ:Disconnect() end
                return
            end
            local alpha = math.clamp((tick() - startT) / dur, 0, 1)
            hrp.CFrame = CFrame.new(pos243):Lerp(offCF, alpha)
            if alpha >= 1 then
                if connZ then connZ:Disconnect() end
            end
        end)
        while running and farmEpoch == myEpoch and (tick() - startT) < dur do task.wait() end
        if connZ then connZ:Disconnect() end
        if not running or farmEpoch ~= myEpoch then return end
        hrp.CFrame = offCF
        toggleProtection(false)
        task.wait(math.random(20, 30) / 10)
        if running and farmEpoch == myEpoch then toggleProtection(true) end
    end)
    if not ok then warn("[Stage243 Error]:", err) end
    isBypassing243 = false
end

local function flyToTarget(target, myEpoch)
    currentTargetPart = target
    local ok, err = pcall(function()
        local hrp = getHrp()
        if not hrp or not target or not running or farmEpoch ~= myEpoch then return end
        if target.Name == "243" then
            handleStage243Bypass(target, myEpoch)
            return
        end
        local startCF, targetCF = hrp.CFrame, target.CFrame * CFrame.new(0, 2, 0)
        local dur, startT = math.max(0.05, (startCF.Position - targetCF.Position).Magnitude / currentFlySpeed), tick()
        local conn
        conn = RunService.RenderStepped:Connect(function()
            if not running or farmEpoch ~= myEpoch or not hrp or not hrp.Parent then
                if conn then conn:Disconnect() end
                return
            end
            local alpha = math.clamp((tick() - startT) / dur, 0, 1)
            hrp.CFrame = startCF:Lerp(targetCF, alpha)
            if alpha >= 1 then
                if conn then conn:Disconnect() end
            end
        end)
        while running and farmEpoch == myEpoch and (tick() - startT) < dur do task.wait() end
        if conn then conn:Disconnect() end
        if not running or farmEpoch ~= myEpoch then return end
        hrp.CFrame = target.CFrame * CFrame.new(0, 1.5, 0)
        if firetouchinterest and target:IsA("BasePart") then
            pcall(function()
                firetouchinterest(hrp, target, 0)
                task.wait(0.05)
                firetouchinterest(hrp, target, 1)
            end)
        end
        toggleProtection(false)
        task.wait(math.random(3, 5) / 10)
        if running and farmEpoch == myEpoch then toggleProtection(true) end
    end)
    if not ok then warn("[FlyToTarget Error]:", err) end
    if farmEpoch == myEpoch then currentTargetPart = nil end
end

local function startFarming()
    farmEpoch = farmEpoch + 1
    local myEpoch = farmEpoch
    running, wasRunningBeforeDeath, isBypassing243, currentTargetPart = true, true, false, nil
    stage251ReachedTime = 0
    toggleProtection(true)
    if onFarmStateChanged then onFarmStateChanged(true) end

    if farmingTask then
        pcall(function() task.cancel(farmingTask) end)
        farmingTask = nil
    end

    farmingTask = task.spawn(function()
        local ok, err = pcall(function()
            local retries = 0
            while running and farmEpoch == myEpoch and retries < 40 do
                local hReady = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
                local cpReady = getCheckpointFolder()
                if hReady and cpReady then
                    break
                end
                retries = retries + 1
                task.wait(0.25)
            end

            local hrp = getHrp()
            local cpFolder = getCheckpointFolder()
            if hrp and cpFolder and running and farmEpoch == myEpoch then
                local cp243, cp242 = cpFolder:FindFirstChild("243"), cpFolder:FindFirstChild("242")
                if cp243 and cp242 and (hrp.Position - cp243.Position).Magnitude <= 25 then
                    local startCF, targetCF = hrp.CFrame, cp242.CFrame * CFrame.new(0, 1.5, 0)
                    local dur, startT = math.max(0.05, (startCF.Position - targetCF.Position).Magnitude / currentFlySpeed), tick()
                    local conn
                    conn = RunService.RenderStepped:Connect(function()
                        if not running or farmEpoch ~= myEpoch or not hrp then
                            if conn then conn:Disconnect() end
                            return
                        end
                        local alpha = math.clamp((tick() - startT) / dur, 0, 1)
                        hrp.CFrame = startCF:Lerp(targetCF, alpha)
                        if alpha >= 1 then
                            if conn then conn:Disconnect() end
                        end
                    end)
                    while running and farmEpoch == myEpoch and (tick() - startT) < dur do task.wait() end
                    if conn then conn:Disconnect() end
                    if running and farmEpoch == myEpoch and hrp then
                        hrp.CFrame = targetCF
                        if firetouchinterest and cp242:IsA("BasePart") then
                            pcall(function()
                                firetouchinterest(hrp, cp242, 0)
                                task.wait(0.05)
                                firetouchinterest(hrp, cp242, 1)
                            end)
                        end
                    end
                    task.wait(math.random(3, 5) / 10)
                end
            end

            local lastStage, stuckT, isSkipping = -999, 0, false
            while running and farmEpoch == myEpoch do
                local h = getHrp()
                if not h then task.wait(0.35); continue end
                local cpFolderLoop = getCheckpointFolder()
                if not cpFolderLoop then task.wait(0.5); continue end

                local curStage, minDist = 0, math.huge
                for _, cp in pairs(cpFolderLoop:GetChildren()) do
                    local n = tonumber(cp.Name)
                    if n and cp:IsA("BasePart") then
                        local d = (h.Position - cp.Position).Magnitude
                        if d < minDist then minDist = d; curStage = n end
                    end
                end

                if lastStage > 20 and curStage <= 5 then
                    stuckT, isSkipping = 0, false
                    currentTargetPart = nil
                end

                if curStage == lastStage then
                    stuckT = stuckT + 0.35
                    if stuckT >= 12 and not isSkipping then
                        isSkipping = true
                        local nextObj = cpFolderLoop:FindFirstChild(tostring(curStage + 1))
                        if nextObj then flyToTarget(nextObj, myEpoch) end
                        stuckT, isSkipping = 0, false
                        task.wait(0.35)
                        continue
                    end
                else
                    lastStage, stuckT = curStage, 0
                end

                local nextTarget = cpFolderLoop:FindFirstChild(tostring(curStage + 1))
                if not nextTarget then
                    for _, cp in pairs(cpFolderLoop:GetChildren()) do
                        local n = tonumber(cp.Name)
                        if n and n > curStage and cp:IsA("BasePart") then
                            if not nextTarget or n < (tonumber(nextTarget.Name) or math.huge) then
                                nextTarget = cp
                            end
                        end
                    end
                end

                if nextTarget then
                    flyToTarget(nextTarget, myEpoch)
                else
                    task.wait(0.5)
                end
            end
        end)
        if not ok then warn("[AutoFarm Loop Error]:", err) end
        if farmEpoch == myEpoch then
            farmingTask = nil
        end
    end)
end

local function stopFarming()
    farmEpoch = farmEpoch + 1
    running, wasRunningBeforeDeath, isBypassing243, currentTargetPart = false, false, false, nil
    toggleProtection(false)
    if onFarmStateChanged then onFarmStateChanged(false) end
end

task.spawn(function()
    while afkGui.Parent do
        pcall(function()
            local curStage = getCurrentStageNum()
            if running and curStage > 0 and curStage % 50 == 0 and curStage ~= lastNotifiedMilestone then
                lastNotifiedMilestone = curStage
                sendNotification("🎉 STAGE MILESTONE!", "Đạt Stage " .. tostring(curStage) .. "!")
            end
            if autoRebirthEnabled and running then
                if curStage == 251 then
                    if stage251ReachedTime == 0 then
                        stage251ReachedTime = tick()
                    elseif tick() - stage251ReachedTime >= 10 then
                        triggerRebirth()
                        stage251ReachedTime = 0
                        task.wait(1.5)
                        if running then startFarming() end
                    end
                else
                    stage251ReachedTime = 0
                end
            end
            if antiAfkEnabled and tick() - lastJumpTime >= 900 then
                lastJumpTime = tick()
                pcall(function()
                    local h = player.Character and player.Character:FindFirstChildOfClass("Humanoid")
                    if h then
                        h.Jump = true
                    else
                        VirtualUser:Button1Down(Vector2.new(0, 0), camera.CFrame)
                        VirtualUser:Button1Up(Vector2.new(0, 0), camera.CFrame)
                    end
                end)
            end
            if afkModeEnabled then
                local el = math.floor(tick() - afkStartTime)
                timeLb.Text = string.format("⏱️ Time AFK: %02dh %02dm %02ds", math.floor(el/3600), math.floor((el%3600)/60), el%60)
                stageLb.Text = "📍 Current Stage: " .. tostring(curStage)
                if curStage >= afkStartStage then stagesGained = curStage - afkStartStage end
                gainedLb.Text = "📈 Stages Farmed: +" .. tostring(stagesGained)
                scoreLb.Text = "🏆 Current Score: " .. tostring(getLeaderstatScore())
            end
        end)
        task.wait(1)
    end
end)

-- ==========================================
-- UI PILL CHÍNH (CHỈ CÓ AUTO FARM + ⚙️ + i) + ICON 27x27 KẸP MÀN HÌNH
-- ==========================================
local uiInitOk, uiInitErr = pcall(function()
    for _, name in ipairs({
        "AutoObby_GodAlways",
        "Loading_ChienDo",
        "AFK_FullScreen_Saver",
        "MegaHackV9_ObbyUGC",
        "MegaHack_StylePick3",
        "MegaHack_PillCompact"
    }) do
        local old = PlayerGui:FindFirstChild(name)
        if old and old ~= afkGui then old:Destroy() end
    end

    local Gui = Instance.new("ScreenGui")
    Gui.Name = "MegaHack_PillCompact"
    Gui.ResetOnSpawn = false
    Gui.IgnoreGuiInset = true
    Gui.DisplayOrder = 2147483647
    Gui.Parent = PlayerGui

    local function corner(obj, r)
        local c = Instance.new("UICorner")
        c.CornerRadius = UDim.new(0, r)
        c.Parent = obj
    end

    local function addStroke(obj, radius, color, thickness)
        local st = Instance.new("UIStroke")
        st.Color = color or Color3.fromRGB(255, 25, 35)
        st.Thickness = thickness or 1
        st.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
        st.LineJoinMode = Enum.LineJoinMode.Round
        st.Parent = obj
        if radius then
            corner(obj, radius)
        end
        return st
    end

    local function clampToScreen(target, x, y)
        local vp = (workspace.CurrentCamera and workspace.CurrentCamera.ViewportSize) or Vector2.new(1280, 720)
        local w = target.AbsoluteSize.X > 0 and target.AbsoluteSize.X or target.Size.X.Offset
        local h = target.AbsoluteSize.Y > 0 and target.AbsoluteSize.Y or target.Size.Y.Offset
        local minX, maxX = 8, math.max(8, vp.X - w - 8)
        local minY, maxY = 8, math.max(8, vp.Y - h - 8)
        return UDim2.fromOffset(math.clamp(x, minX, maxX), math.clamp(y, minY, maxY))
    end

    local function centerOffset(w, h, dx, dy)
        local vp = (workspace.CurrentCamera and workspace.CurrentCamera.ViewportSize) or Vector2.new(1280, 720)
        return (vp.X - w) * 0.5 + (dx or 0), (vp.Y - h) * 0.5 + (dy or 0)
    end

    -- Khóa chỉ cho phép 1 UI duy nhất được kéo tại một thời điểm
    local activeDragTarget = nil
    local activeDragInput = nil
    local activeDragStartInputPos = nil
    local activeDragStartGuiPos = nil
    local activeDragStateConn = nil

    local function stopActiveDrag()
        activeDragTarget = nil
        activeDragInput = nil
        activeDragStartInputPos = nil
        activeDragStartGuiPos = nil
        if activeDragStateConn then
            activeDragStateConn:Disconnect()
            activeDragStateConn = nil
        end
    end

    UserInputService.InputChanged:Connect(function(input)
        if activeDragTarget == nil or activeDragInput == nil or input ~= activeDragInput then
            return
        end
        if not activeDragStartInputPos or not activeDragStartGuiPos then
            return
        end
        if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseMovement then
            local curPos = Vector2.new(input.Position.X, input.Position.Y)
            local delta = curPos - activeDragStartInputPos
            local nextPos = UDim2.new(
                activeDragStartGuiPos.X.Scale,
                activeDragStartGuiPos.X.Offset + delta.X,
                activeDragStartGuiPos.Y.Scale,
                activeDragStartGuiPos.Y.Offset + delta.Y
            )
            activeDragTarget.Position = clampToScreen(activeDragTarget, nextPos.X.Offset, nextPos.Y.Offset)
        end
    end)

    UserInputService.InputEnded:Connect(function(input)
        if activeDragInput ~= nil and input == activeDragInput then
            stopActiveDrag()
        end
    end)

    local function makeDraggable(g, handle)
        local dragTarget = g
        local dragHandle = handle or g
        if not dragTarget or not dragHandle then return end

        dragHandle.InputBegan:Connect(function(input)
            -- Nếu đang có UI khác được kéo thì bỏ qua hoàn toàn để tay lỡ quẹt không kéo theo UI khác
            if activeDragTarget ~= nil and activeDragTarget ~= dragTarget then
                return
            end
            if activeDragInput ~= nil then
                return
            end
            if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
                activeDragTarget = dragTarget
                activeDragInput = input
                activeDragStartInputPos = Vector2.new(input.Position.X, input.Position.Y)
                activeDragStartGuiPos = dragTarget.Position

                if activeDragStateConn then
                    activeDragStateConn:Disconnect()
                    activeDragStateConn = nil
                end
                activeDragStateConn = input.Changed:Connect(function()
                    if input == activeDragInput and (
                        input.UserInputState == Enum.UserInputState.End or
                        input.UserInputState == Enum.UserInputState.Cancel
                    ) then
                        stopActiveDrag()
                    end
                end)
            end
        end)
    end

    local function makeDragClamped(target, handle)
        makeDraggable(target, handle)
    end

    local function redDots(parent)
        task.spawn(function()
            while parent and parent.Parent do
                pcall(function()
                    if parent.Visible and not afkModeEnabled then
                        local dot = Instance.new("Frame", parent)
                        dot.Size = UDim2.fromOffset(2, 2)
                        dot.Position = UDim2.fromScale(math.random(), math.random())
                        dot.BackgroundColor3 = Color3.fromRGB(255, 30, 30)
                        dot.BorderSizePixel = 0
                        dot.ZIndex = parent.ZIndex + 1
                        TweenService:Create(dot, TweenInfo.new(2), {
                            Position = UDim2.fromScale(math.random(), math.random()),
                            BackgroundTransparency = 1
                        }):Play()
                        Debris:AddItem(dot, 2)
                    end
                end)
                task.wait(0.18)
            end
        end)
    end

    local uiShown = true
    local settingsDesiredVisible = false
    local infoDesiredVisible = false

    -- Bảng i (Info Board) - spawn giữa màn hình
    local infoPanel = Instance.new("TextButton", Gui)
    infoPanel.Size = UDim2.fromOffset(310, 175)
    do
        local ix, iy = centerOffset(310, 175, 40, 0)
        infoPanel.Position = clampToScreen(infoPanel, ix, iy)
    end
    infoPanel.BackgroundColor3 = Color3.fromRGB(12, 12, 15)
    infoPanel.BackgroundTransparency = 0.08
    infoPanel.BorderSizePixel = 0
    infoPanel.Text = ""
    infoPanel.AutoButtonColor = false
    infoPanel.Visible = false
    infoPanel.ZIndex = 120
    addStroke(infoPanel, 12, Color3.fromRGB(255, 25, 35), 1)
    redDots(infoPanel)
    makeDragClamped(infoPanel, infoPanel)

    local infoLbl = Instance.new("TextLabel", infoPanel)
    infoLbl.Size = UDim2.new(1, -20, 1, -20)
    infoLbl.Position = UDim2.fromOffset(10, 10)
    infoLbl.BackgroundTransparency = 1
    infoLbl.Text = "-INFO BOARD-\n-Version 1.2 beta (VIP+🐧) 01 Fix Syntax-\n+ Fixed syntax typo error in protection toggle\n+ Golden Hour Shader V15 ready\n+ Stable Execution on Delta Mobile\n\n(Chạm bảng để đóng)"
    infoLbl.TextColor3 = Color3.new(1, 1, 1)
    infoLbl.Font = Enum.Font.GothamMedium
    infoLbl.TextSize = 12
    infoLbl.TextWrapped = true
    infoLbl.ZIndex = 121
    infoPanel.MouseButton1Click:Connect(function()
        infoDesiredVisible = false
        infoPanel.Visible = false
    end)

    -- Bảng ⚙️ (Settings chứa toàn bộ tính năng còn lại) - spawn giữa màn hình, 1 lớp nền chính + bo góc khít viền đỏ
    local settingsPanel = Instance.new("Frame", Gui)
    settingsPanel.Size = UDim2.fromOffset(232, 236)
    do
        local sx, sy = centerOffset(232, 236, 48, 0)
        settingsPanel.Position = clampToScreen(settingsPanel, sx, sy)
    end
    settingsPanel.BackgroundTransparency = 1
    settingsPanel.BorderSizePixel = 0
    settingsPanel.ClipsDescendants = false
    settingsPanel.Visible = false
    settingsPanel.ZIndex = 100
    addStroke(settingsPanel, 12, Color3.fromRGB(255, 25, 35), 1)

    local sBg = Instance.new("Frame", settingsPanel)
    sBg.Name = "sBg"
    sBg.Size = UDim2.new(1, 0, 1, 0)
    sBg.Position = UDim2.fromOffset(0, 0)
    sBg.BackgroundColor3 = Color3.fromRGB(12, 12, 15)
    sBg.BackgroundTransparency = 0
    sBg.BorderSizePixel = 0
    sBg.ClipsDescendants = true
    sBg.ZIndex = 100
    corner(sBg, 12)

    redDots(sBg)
    makeDragClamped(settingsPanel, settingsPanel)

    local sHead = Instance.new("Frame", sBg)
    sHead.Name = "sHead"
    sHead.Size = UDim2.new(1, 0, 0, 28)
    sHead.Position = UDim2.fromOffset(0, 0)
    sHead.BackgroundColor3 = Color3.fromRGB(24, 10, 13)
    sHead.BorderSizePixel = 0
    sHead.ClipsDescendants = true
    sHead.ZIndex = 102
    corner(sHead, 12)

    local sHeadBottomFill = Instance.new("Frame", sHead)
    sHeadBottomFill.Name = "sHeadBottomFill"
    sHeadBottomFill.Size = UDim2.new(1, 0, 0, 12)
    sHeadBottomFill.Position = UDim2.new(0, 0, 1, -12)
    sHeadBottomFill.BackgroundColor3 = Color3.fromRGB(24, 10, 13)
    sHeadBottomFill.BorderSizePixel = 0
    sHeadBottomFill.ZIndex = 102

    local sTitle = Instance.new("TextLabel", sHead)
    sTitle.Size = UDim2.new(1, -34, 1, 0)
    sTitle.Position = UDim2.fromOffset(10, 0)
    sTitle.BackgroundTransparency = 1
    sTitle.Text = "⚙️ SETTINGS"
    sTitle.TextColor3 = Color3.fromRGB(255, 65, 65)
    sTitle.Font = Enum.Font.GothamBlack
    sTitle.TextSize = 11
    sTitle.TextXAlignment = Enum.TextXAlignment.Left
    sTitle.ZIndex = 103

    local sClose = Instance.new("TextButton", sHead)
    sClose.Size = UDim2.fromOffset(20, 20)
    sClose.Position = UDim2.new(1, -24, 0, 4)
    sClose.BackgroundColor3 = Color3.fromRGB(40, 14, 18)
    sClose.BorderSizePixel = 0
    sClose.Text = "×"
    sClose.TextColor3 = Color3.new(1, 1, 1)
    sClose.Font = Enum.Font.GothamBold
    sClose.TextSize = 13
    sClose.ZIndex = 104
    corner(sClose, 6)
    sClose.MouseButton1Click:Connect(function()
        settingsDesiredVisible = false
        settingsPanel.Visible = false
    end)

    local sScroll = Instance.new("ScrollingFrame", sBg)
    sScroll.Name = "sScroll"
    sScroll.Size = UDim2.new(1, -12, 1, -36)
    sScroll.Position = UDim2.fromOffset(6, 32)
    sScroll.BackgroundTransparency = 1
    sScroll.BorderSizePixel = 0
    sScroll.ScrollBarThickness = 2
    sScroll.ScrollBarImageColor3 = Color3.fromRGB(255, 30, 30)
    sScroll.CanvasSize = UDim2.new(0, 0, 0, 345)
    sScroll.ZIndex = 102

    local sList = Instance.new("UIListLayout", sScroll)
    sList.Padding = UDim.new(0, 4)

    local function addSettingToggle(labelText, initVal, onToggle)
        local btn = Instance.new("TextButton", sScroll)
        btn.Size = UDim2.new(1, -4, 0, 25)
        btn.BackgroundColor3 = initVal and Color3.fromRGB(28, 42, 34) or Color3.fromRGB(22, 22, 27)
        btn.BorderSizePixel = 0
        btn.Text = ""
        btn.AutoButtonColor = false
        btn.ZIndex = 103
        corner(btn, 7)

        local lbl = Instance.new("TextLabel", btn)
        lbl.Size = UDim2.new(1, -44, 1, 0)
        lbl.Position = UDim2.fromOffset(8, 0)
        lbl.BackgroundTransparency = 1
        lbl.Text = labelText
        lbl.TextColor3 = Color3.fromRGB(230, 230, 235)
        lbl.Font = Enum.Font.GothamBold
        lbl.TextSize = 10
        lbl.TextXAlignment = Enum.TextXAlignment.Left
        lbl.ZIndex = 104

        local dot = Instance.new("Frame", btn)
        dot.Size = UDim2.fromOffset(10, 10)
        dot.Position = UDim2.new(1, -18, 0.5, -5)
        dot.BackgroundColor3 = initVal and Color3.fromRGB(0, 230, 120) or Color3.fromRGB(70, 70, 78)
        dot.BorderSizePixel = 0
        dot.ZIndex = 105
        corner(dot, 5)

        local state = initVal
        btn.Activated:Connect(function()
            state = not state
            dot.BackgroundColor3 = state and Color3.fromRGB(0, 230, 120) or Color3.fromRGB(70, 70, 78)
            btn.BackgroundColor3 = state and Color3.fromRGB(28, 42, 34) or Color3.fromRGB(22, 22, 27)
            pcall(onToggle, state)
        end)
    end

    local function addSettingAction(labelText, onClick)
        local btn = Instance.new("TextButton", sScroll)
        btn.Size = UDim2.new(1, -4, 0, 25)
        btn.BackgroundColor3 = Color3.fromRGB(24, 24, 30)
        btn.BorderSizePixel = 0
        btn.Text = labelText
        btn.TextColor3 = Color3.fromRGB(235, 235, 240)
        btn.Font = Enum.Font.GothamBold
        btn.TextSize = 10
        btn.AutoButtonColor = false
        btn.ZIndex = 103
        corner(btn, 7)
        btn.Activated:Connect(function() pcall(onClick, btn) end)
        return btn
    end

    addSettingToggle("Auto Rebirth (251)", autoRebirthEnabled, function(v) autoRebirthEnabled = v end)
    addSettingToggle("ESP Lines", espEnabled, function(v) espEnabled = v end)
    addSettingToggle("Player ESP", playerEspEnabled, function(v) playerEspEnabled = v end)
    addSettingToggle("Player Highlight", playerHighlightEnabled, function(v) playerHighlightEnabled = v; updatePlayerHighlight() end)
    addSettingToggle("Shader V131", shaderEnabled, function(v)
        shaderEnabled = v
        if v then enableShader() else disableShader() end
    end)
    addSettingToggle("Free Cam", freeCamEnabled, function(v)
        freeCamEnabled = v
        lockPlayerCharacter(v)
        if v then
            freeCamPos = camera.CFrame.Position
            local _, y, _ = camera.CFrame:ToOrientation()
            freeCamYaw, freeCamPitch = y, 0
        else
            camera.CameraType = Enum.CameraType.Custom
        end
    end)
    addSettingToggle("Anti-AFK (15m)", antiAfkEnabled, function(v) antiAfkEnabled = v end)
    addSettingToggle("AFK Mode", afkModeEnabled, function(v) setAfkMode(v) end)

    local flyBtn = addSettingAction("Fly Speed (20-70): " .. tostring(currentFlySpeed), nil)
    flyBtn.Activated:Connect(function()
        currentFlySpeed = (currentFlySpeed >= 70) and 20 or (currentFlySpeed + 5)
        flyBtn.Text = "Fly Speed (20-70): " .. tostring(currentFlySpeed)
    end)

    addSettingAction("FC Speed (40-100): " .. tostring(freeCamSpeed), function(btn)
        freeCamSpeed = (freeCamSpeed >= 100) and 40 or (freeCamSpeed + 20)
        btn.Text = "FC Speed (40-100): " .. tostring(freeCamSpeed)
    end)

    addSettingAction("Rejoin Server", function() autoRejoin() end)

    -- Thanh Pill chính: CHỈ CÓ Auto Farm + ⚙️ + i - thêm khoảng trống phía trên để dễ kéo
    local pillBar = Instance.new("Frame", Gui)
    pillBar.Size = UDim2.fromOffset(186, 48)
    do
        local px, py = centerOffset(186, 48, -110, 0)
        pillBar.Position = clampToScreen(pillBar, px, py)
    end
    pillBar.BackgroundColor3 = Color3.fromRGB(13, 13, 15)
    pillBar.BorderSizePixel = 0
    pillBar.ZIndex = 40
    addStroke(pillBar, 19, Color3.fromRGB(255, 25, 35), 1)
    redDots(pillBar)
    makeDragClamped(pillBar, pillBar)

    local farmBtn = Instance.new("TextButton", pillBar)
    farmBtn.Size = UDim2.fromOffset(112, 26)
    farmBtn.Position = UDim2.fromOffset(6, 15)
    farmBtn.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
    farmBtn.BorderSizePixel = 0
    farmBtn.Text = "Auto Farm"
    farmBtn.TextColor3 = Color3.new(1, 1, 1)
    farmBtn.Font = Enum.Font.GothamBold
    farmBtn.TextSize = 11
    farmBtn.AutoButtonColor = false
    farmBtn.ZIndex = 42
    corner(farmBtn, 13)

    onFarmStateChanged = function(isOn)
        if isOn then
            farmBtn.BackgroundColor3 = Color3.fromRGB(220, 25, 35)
            farmBtn.TextColor3 = Color3.new(1, 1, 1)
        else
            farmBtn.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
            farmBtn.TextColor3 = Color3.new(1, 1, 1)
        end
    end

    farmBtn.Activated:Connect(function()
        if running then stopFarming() else startFarming() end
    end)

    local btnGear = Instance.new("TextButton", pillBar)
    btnGear.Size = UDim2.fromOffset(26, 26)
    btnGear.Position = UDim2.new(1, -58, 0, 15)
    btnGear.BackgroundColor3 = Color3.fromRGB(26, 26, 32)
    btnGear.BorderSizePixel = 0
    btnGear.Text = "⚙️"
    btnGear.TextSize = 12
    btnGear.ZIndex = 42
    corner(btnGear, 13)
    btnGear.MouseButton1Click:Connect(function()
        settingsDesiredVisible = not settingsDesiredVisible
        settingsPanel.Visible = uiShown and settingsDesiredVisible
    end)

    local btnInfo = Instance.new("TextButton", pillBar)
    btnInfo.Size = UDim2.fromOffset(26, 26)
    btnInfo.Position = UDim2.new(1, -31, 0, 15)
    btnInfo.BackgroundColor3 = Color3.fromRGB(26, 26, 32)
    btnInfo.BorderSizePixel = 0
    btnInfo.Text = "i"
    btnInfo.TextColor3 = Color3.fromRGB(255, 70, 70)
    btnInfo.Font = Enum.Font.GothamBlack
    btnInfo.TextSize = 12
    btnInfo.ZIndex = 42
    corner(btnInfo, 13)
    btnInfo.MouseButton1Click:Connect(function()
        infoDesiredVisible = not infoDesiredVisible
        infoPanel.Visible = uiShown and infoDesiredVisible
    end)

    -- Icon thu nhỏ bằng 1/2 (27x27) có giới hạn trong màn hình
    local toggleIcon = Instance.new("TextButton")
    toggleIcon.Name = "MegaHackToggle"
    toggleIcon.Size = UDim2.fromOffset(27, 27)
    toggleIcon.BackgroundColor3 = Color3.fromRGB(14, 14, 16)
    toggleIcon.BorderSizePixel = 0
    toggleIcon.Text = ""
    toggleIcon.AutoButtonColor = false
    toggleIcon.ZIndex = 300
    toggleIcon.Parent = Gui
    toggleIcon.Position = clampToScreen(toggleIcon, 16, 170)
    addStroke(toggleIcon, 7, Color3.fromRGB(255, 0, 40), 1.5)

    local iconTxt = Instance.new("TextLabel", toggleIcon)
    iconTxt.Size = UDim2.new(1, -2, 0, 17)
    iconTxt.Position = UDim2.fromOffset(1, 3)
    iconTxt.BackgroundTransparency = 1
    iconTxt.Text = "MEGA\nHACK"
    iconTxt.TextColor3 = Color3.fromRGB(255, 45, 45)
    iconTxt.Font = Enum.Font.GothamBlack
    iconTxt.TextSize = 6
    pcall(function() iconTxt.LineHeight = 0.9 end)
    iconTxt.ZIndex = 302

    local iconBar = Instance.new("Frame", toggleIcon)
    iconBar.Size = UDim2.fromOffset(15, 2)
    iconBar.Position = UDim2.new(0.5, -7.5, 0, 22)
    iconBar.BackgroundColor3 = Color3.fromRGB(0, 230, 120)
    iconBar.BorderSizePixel = 0
    iconBar.ZIndex = 302
    corner(iconBar, 2)

    makeDraggable(toggleIcon, toggleIcon)
    do
        local tapInput = nil
        local tapStart = nil
        toggleIcon.InputBegan:Connect(function(inp)
            if tapInput == nil and (inp.UserInputType == Enum.UserInputType.Touch or inp.UserInputType == Enum.UserInputType.MouseButton1) then
                tapInput = inp
                tapStart = Vector2.new(inp.Position.X, inp.Position.Y)
            end
        end)
        toggleIcon.InputEnded:Connect(function(inp)
            if tapInput ~= nil and inp == tapInput then
                local dist = (Vector2.new(inp.Position.X, inp.Position.Y) - tapStart).Magnitude
                tapInput = nil
                tapStart = nil
                if dist <= 6 then
                    uiShown = not uiShown
                    iconBar.BackgroundColor3 = uiShown and Color3.fromRGB(0, 230, 120) or Color3.fromRGB(255, 35, 35)
                    pillBar.Visible = uiShown
                    settingsPanel.Visible = uiShown and settingsDesiredVisible
                    infoPanel.Visible = uiShown and infoDesiredVisible
                end
            end
        end)
    end
end)

if not uiInitOk then
    warn("[UI Init Error]:", uiInitErr)
    releaseScriptLock()
end

local function createLoadingScreen()
    pcall(function()
        local gui = Instance.new("ScreenGui", PlayerGui)
        gui.Name = "Loading_ChienDo"
        gui.DisplayOrder = 999

        local bg = Instance.new("Frame", gui)
        bg.Size = UDim2.new(1, 0, 1, 0)
        bg.BackgroundColor3 = Color3.new(0, 0, 0)
        bg.BackgroundTransparency = 0.2
        bg.BorderSizePixel = 0

        local c = Instance.new("Frame", bg)
        c.Size = UDim2.new(0, 600, 0, 100)
        c.Position = UDim2.new(0.5, -300, 0.5, -50)
        c.BackgroundTransparency = 1

        local tc = Instance.new("Frame", c)
        tc.Size = UDim2.new(1, 0, 0, 60)
        tc.BackgroundTransparency = 1

        local l = Instance.new("UIListLayout", tc)
        l.FillDirection = Enum.FillDirection.Horizontal
        l.HorizontalAlignment = Enum.HorizontalAlignment.Center
        l.VerticalAlignment = Enum.VerticalAlignment.Center

        local sub = Instance.new("TextLabel", c)
        sub.Size = UDim2.new(1, 0, 0, 30)
        sub.Position = UDim2.new(0, 0, 0, 65)
        sub.BackgroundTransparency = 1
        sub.Text = "Owner TikTok: chiendo_not_chiendo"
        sub.TextColor3 = Color3.fromRGB(180, 180, 180)
        sub.Font = Enum.Font.Gotham
        sub.TextSize = 16
        sub.TextTransparency = 1

        task.spawn(function()
            for _ = 1, 90 do
                task.spawn(function()
                    pcall(function()
                        local dot = Instance.new("Frame", bg)
                        dot.Size = UDim2.new(0, 5, 0, 5)
                        dot.BackgroundColor3 = Color3.new(1, 0, 0)
                        dot.BorderSizePixel = 0
                        dot.Position = UDim2.new(math.random(), 0, math.random(), 0)
                        Instance.new("UICorner", dot)
                        TweenService:Create(dot, TweenInfo.new(2, Enum.EasingStyle.Linear), {
                            Position = UDim2.new(math.random(), 0, math.random(), 0),
                            BackgroundTransparency = 1
                        }):Play()
                    end)
                end)
            end
        end)

        local labels = {}
        for _, code in utf8.codes("OBBY FOR UGC") do
            local lb = Instance.new("TextLabel", tc)
            lb.Size = UDim2.new(0, 26, 1, 0)
            lb.BackgroundTransparency = 1
            lb.Text = utf8.char(code)
            lb.TextColor3 = Color3.new(1, 0, 0)
            lb.Font = Enum.Font.GothamBold
            lb.TextSize = 36
            lb.TextTransparency = 1
            lb.Position = UDim2.new(0, 0, 0, 60)
            table.insert(labels, lb)
        end

        task.spawn(function()
            for _, lb in ipairs(labels) do
                TweenService:Create(lb, TweenInfo.new(0.4, Enum.EasingStyle.Back), {
                    Position = UDim2.new(0, 0, 0, 0),
                    TextTransparency = 0
                }):Play()
                task.wait(0.08)
            end
            TweenService:Create(sub, TweenInfo.new(0.5), {TextTransparency = 0}):Play()
        end)

        task.wait(3)
        if gui and gui.Parent then gui:Destroy() end
    end)
end

task.spawn(createLoadingScreen)

player.CharacterAdded:Connect(function(newChar)
    toggleProtection(false)
    currentTargetPart = nil
    isBypassing243 = false
    if freeCamEnabled then lockPlayerCharacter(true) end
    if wasRunningBeforeDeath then
        task.spawn(function()
            newChar:WaitForChild("HumanoidRootPart", 9e9)
            task.wait(1)
            if wasRunningBeforeDeath then
                startFarming()
            end
        end)
    else
        if onFarmStateChanged then onFarmStateChanged(false) end
    end
end)

if _G.IsAutoRejoin then
    _G.IsAutoRejoin = nil
    task.spawn(function()
        local char = player.Character or player.CharacterAdded:Wait()
        char:WaitForChild("HumanoidRootPart", 9e9)
        task.wait(1.5)
        startFarming()
    end)
end
