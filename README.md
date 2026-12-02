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
-- UI CHÍNH: MẪU 4 + DECO 4A XANH LÁ + ARCADE + ANIMATION MỌI NÚT
-- ==========================================
local GREEN_MAIN = Color3.fromRGB(0, 230, 120)
local GREEN_BRIGHT = Color3.fromRGB(95, 255, 175)
local GREEN_DARK_BG = Color3.fromRGB(10, 28, 19)
local GREEN_BTN_ACTIVE = Color3.fromRGB(16, 56, 36)
local BG_DARK = Color3.fromRGB(9, 15, 12)
local CARD_DARK = Color3.fromRGB(12, 20, 16)
local BTN_IDLE = Color3.fromRGB(18, 28, 23)

local function attachButtonAnim(btn, opts)
    opts = opts or {}
    local baseSize = btn.Size
    local pressScale = opts.pressScale or 0.93
    local hoverScale = opts.hoverScale or 1.04

    local function tweenSize(mult, dur)
        local w = math.round(baseSize.X.Offset * mult)
        local h = math.round(baseSize.Y.Offset * mult)
        TweenService:Create(btn, TweenInfo.new(dur or 0.1, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
            Size = UDim2.new(baseSize.X.Scale, w, baseSize.Y.Scale, h)
        }):Play()
    end

    btn.MouseEnter:Connect(function() tweenSize(hoverScale, 0.12) end)
    btn.MouseLeave:Connect(function() tweenSize(1, 0.12) end)

    btn.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            tweenSize(pressScale, 0.07)
        end
    end)

    btn.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            tweenSize(hoverScale, 0.12)
            task.delay(0.14, function()
                if btn and btn.Parent then
                    tweenSize(1, 0.12)
                end
            end)
        end
    end)
end

local function applyGreenDeco4A(frame, baseZ)
    local z = baseZ or (frame.ZIndex + 1)

    local inner = Instance.new("Frame")
    inner.Name = "Deco4A_Inner"
    inner.Size = UDim2.new(1, -6, 1, -6)
    inner.Position = UDim2.fromOffset(3, 3)
    inner.BackgroundTransparency = 1
    inner.BorderSizePixel = 0
    inner.ZIndex = z
    inner.Parent = frame
    local cInner = Instance.new("UICorner")
    cInner.CornerRadius = UDim.new(0, 10)
    cInner.Parent = inner

    local inStroke = Instance.new("UIStroke")
    inStroke.Color = GREEN_BRIGHT
    inStroke.Thickness = 0.85
    inStroke.Transparency = 0.7
    inStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    inStroke.Parent = inner

    local topPulse = Instance.new("Frame")
    topPulse.Name = "Deco4A_TopPulse"
    topPulse.Size = UDim2.new(0.45, 0, 0, 2)
    topPulse.Position = UDim2.new(0.275, 0, 0, 1)
    topPulse.BackgroundColor3 = GREEN_MAIN
    topPulse.BackgroundTransparency = 0.15
    topPulse.BorderSizePixel = 0
    topPulse.ZIndex = z + 1
    topPulse.Parent = frame
    local cTop = Instance.new("UICorner")
    cTop.CornerRadius = UDim.new(0, 2)
    cTop.Parent = topPulse

    local leftTick = Instance.new("Frame")
    leftTick.Name = "Deco4A_LeftTick"
    leftTick.Size = UDim2.fromOffset(14, 2)
    leftTick.Position = UDim2.new(0, 10, 1, -3)
    leftTick.BackgroundColor3 = GREEN_BRIGHT
    leftTick.BackgroundTransparency = 0.2
    leftTick.BorderSizePixel = 0
    leftTick.ZIndex = z + 1
    leftTick.Parent = frame
    local cLT = Instance.new("UICorner")
    cLT.CornerRadius = UDim.new(0, 2)
    cLT.Parent = leftTick

    local rightTick = Instance.new("Frame")
    rightTick.Name = "Deco4A_RightTick"
    rightTick.Size = UDim2.fromOffset(14, 2)
    rightTick.Position = UDim2.new(1, -24, 1, -3)
    rightTick.BackgroundColor3 = GREEN_BRIGHT
    rightTick.BackgroundTransparency = 0.2
    rightTick.BorderSizePixel = 0
    rightTick.ZIndex = z + 1
    rightTick.Parent = frame
    local cRT = Instance.new("UICorner")
    cRT.CornerRadius = UDim.new(0, 2)
    cRT.Parent = rightTick

    task.spawn(function()
        while frame and frame.Parent do
            if frame.Visible then
                TweenService:Create(topPulse, TweenInfo.new(1.1, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {
                    Size = UDim2.new(0.75, 0, 0, 2),
                    Position = UDim2.new(0.125, 0, 0, 1),
                    BackgroundTransparency = 0.05
                }):Play()
                TweenService:Create(inStroke, TweenInfo.new(1.1, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {
                    Transparency = 0.4
                }):Play()
                task.wait(1.15)
                TweenService:Create(topPulse, TweenInfo.new(1.1, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {
                    Size = UDim2.new(0.35, 0, 0, 2),
                    Position = UDim2.new(0.325, 0, 0, 1),
                    BackgroundTransparency = 0.45
                }):Play()
                TweenService:Create(inStroke, TweenInfo.new(1.1, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {
                    Transparency = 0.72
                }):Play()
                task.wait(1.15)
            else
                task.wait(0.3)
            end
        end
    end)
end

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
        st.Color = color or GREEN_MAIN
        st.Thickness = thickness or 1.4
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

    local uiShown = true
    local settingsDesiredVisible = false
    local infoDesiredVisible = false

    -- Bảng i (Info Board) - Xanh lá + Arcade + Deco 4A
    local infoPanel = Instance.new("TextButton", Gui)
    infoPanel.Size = UDim2.fromOffset(310, 175)
    do
        local ix, iy = centerOffset(310, 175, 40, 0)
        infoPanel.Position = clampToScreen(infoPanel, ix, iy)
    end
    infoPanel.BackgroundColor3 = BG_DARK
    infoPanel.BackgroundTransparency = 0.06
    infoPanel.BorderSizePixel = 0
    infoPanel.Text = ""
    infoPanel.AutoButtonColor = false
    infoPanel.Visible = false
    infoPanel.ZIndex = 120
    addStroke(infoPanel, 12, GREEN_MAIN, 1.4)
    applyGreenDeco4A(infoPanel, 121)
    makeDragClamped(infoPanel, infoPanel)

    local infoLbl = Instance.new("TextLabel", infoPanel)
    infoLbl.Size = UDim2.new(1, -24, 1, -24)
    infoLbl.Position = UDim2.fromOffset(12, 12)
    infoLbl.BackgroundTransparency = 1
    infoLbl.Text = "-INFO BOARD-\n-Version 1.2 beta (VIP+🐧) 01 Fix Syntax-\n+ Fixed syntax typo error in protection toggle\n+ Golden Hour Shader V15 ready\n+ Stable Execution on Delta Mobile\n\n(Chạm bảng để đóng)"
    infoLbl.TextColor3 = GREEN_BRIGHT
    infoLbl.Font = Enum.Font.Arcade
    infoLbl.TextSize = 10
    infoLbl.TextWrapped = true
    infoLbl.ZIndex = 123
    infoPanel.MouseButton1Click:Connect(function()
        infoDesiredVisible = false
        infoPanel.Visible = false
    end)

    -- Bảng ⚙️ (Settings) - Xanh lá + Arcade + Deco 4A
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
    addStroke(settingsPanel, 12, GREEN_MAIN, 1.4)

    local sBg = Instance.new("Frame", settingsPanel)
    sBg.Name = "sBg"
    sBg.Size = UDim2.new(1, 0, 1, 0)
    sBg.Position = UDim2.fromOffset(0, 0)
    sBg.BackgroundColor3 = BG_DARK
    sBg.BackgroundTransparency = 0.06
    sBg.BorderSizePixel = 0
    sBg.ClipsDescendants = true
    sBg.ZIndex = 100
    corner(sBg, 12)

    applyGreenDeco4A(sBg, 101)
    makeDragClamped(settingsPanel, settingsPanel)

    local sHead = Instance.new("Frame", sBg)
    sHead.Name = "sHead"
    sHead.Size = UDim2.new(1, -16, 0, 28)
    sHead.Position = UDim2.fromOffset(8, 6)
    sHead.BackgroundColor3 = GREEN_DARK_BG
    sHead.BorderSizePixel = 0
    sHead.ClipsDescendants = true
    sHead.ZIndex = 103
    corner(sHead, 7)

    local sTitle = Instance.new("TextLabel", sHead)
    sTitle.Size = UDim2.new(1, -34, 1, 0)
    sTitle.Position = UDim2.fromOffset(8, 0)
    sTitle.BackgroundTransparency = 1
    sTitle.Text = "SETTINGS"
    sTitle.TextColor3 = GREEN_MAIN
    sTitle.Font = Enum.Font.Arcade
    sTitle.TextSize = 10
    sTitle.TextXAlignment = Enum.TextXAlignment.Left
    sTitle.ZIndex = 104

    local sClose = Instance.new("TextButton", sHead)
    sClose.Size = UDim2.fromOffset(20, 20)
    sClose.Position = UDim2.new(1, -23, 0.5, -10)
    sClose.BackgroundColor3 = BTN_IDLE
    sClose.BorderSizePixel = 0
    sClose.Text = "X"
    sClose.TextColor3 = GREEN_BRIGHT
    sClose.Font = Enum.Font.Arcade
    sClose.TextSize = 10
    sClose.AutoButtonColor = false
    sClose.ZIndex = 105
    corner(sClose, 5)
    attachButtonAnim(sClose)
    sClose.MouseButton1Click:Connect(function()
        settingsDesiredVisible = false
        settingsPanel.Visible = false
    end)

    local sScroll = Instance.new("ScrollingFrame", sBg)
    sScroll.Name = "sScroll"
    sScroll.Size = UDim2.new(1, -16, 1, -44)
    sScroll.Position = UDim2.fromOffset(8, 38)
    sScroll.BackgroundTransparency = 1
    sScroll.BorderSizePixel = 0
    sScroll.ScrollBarThickness = 2
    sScroll.ScrollBarImageColor3 = GREEN_MAIN
    sScroll.CanvasSize = UDim2.new(0, 0, 0, 345)
    sScroll.ZIndex = 103

    local sList = Instance.new("UIListLayout", sScroll)
    sList.Padding = UDim.new(0, 4)

    local function addSettingToggle(labelText, initVal, onToggle)
        local btn = Instance.new("TextButton", sScroll)
        btn.Size = UDim2.new(1, -4, 0, 25)
        btn.BackgroundColor3 = initVal and GREEN_BTN_ACTIVE or BTN_IDLE
        btn.BorderSizePixel = 0
        btn.Text = ""
        btn.AutoButtonColor = false
        btn.ZIndex = 104
        corner(btn, 7)

        local lbl = Instance.new("TextLabel", btn)
        lbl.Size = UDim2.new(1, -44, 1, 0)
        lbl.Position = UDim2.fromOffset(8, 0)
        lbl.BackgroundTransparency = 1
        lbl.Text = string.upper(labelText)
        lbl.TextColor3 = initVal and GREEN_BRIGHT or Color3.fromRGB(215, 250, 230)
        lbl.Font = Enum.Font.Arcade
        lbl.TextSize = 9
        lbl.TextXAlignment = Enum.TextXAlignment.Left
        lbl.ZIndex = 105

        local dot = Instance.new("Frame", btn)
        dot.Size = UDim2.fromOffset(10, 10)
        dot.Position = UDim2.new(1, -18, 0.5, -5)
        dot.BackgroundColor3 = initVal and GREEN_MAIN or Color3.fromRGB(35, 70, 52)
        dot.BorderSizePixel = 0
        dot.ZIndex = 106
        corner(dot, 5)

        attachButtonAnim(btn)

        local state = initVal
        btn.Activated:Connect(function()
            state = not state
            TweenService:Create(dot, TweenInfo.new(0.15), {
                BackgroundColor3 = state and GREEN_MAIN or Color3.fromRGB(35, 70, 52)
            }):Play()
            TweenService:Create(btn, TweenInfo.new(0.15), {
                BackgroundColor3 = state and GREEN_BTN_ACTIVE or BTN_IDLE
            }):Play()
            lbl.TextColor3 = state and GREEN_BRIGHT or Color3.fromRGB(215, 250, 230)
            pcall(onToggle, state)
        end)
    end

    local function addSettingAction(labelText, onClick)
        local btn = Instance.new("TextButton", sScroll)
        btn.Size = UDim2.new(1, -4, 0, 25)
        btn.BackgroundColor3 = BTN_IDLE
        btn.BorderSizePixel = 0
        btn.Text = string.upper(labelText)
        btn.TextColor3 = GREEN_BRIGHT
        btn.Font = Enum.Font.Arcade
        btn.TextSize = 9
        btn.AutoButtonColor = false
        btn.ZIndex = 104
        corner(btn, 7)
        attachButtonAnim(btn)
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
        flyBtn.Text = "FLY SPEED (20-70): " .. tostring(currentFlySpeed)
    end)

    addSettingAction("FC Speed (40-100): " .. tostring(freeCamSpeed), function(btn)
        freeCamSpeed = (freeCamSpeed >= 100) and 40 or (freeCamSpeed + 20)
        btn.Text = "FC SPEED (40-100): " .. tostring(freeCamSpeed)
    end)

    addSettingAction("Rejoin Server", function() autoRejoin() end)

    -- Thanh Pill chính: Xanh lá + Arcade + Deco 4A + Animation mọi nút
    local pillBar = Instance.new("Frame", Gui)
    pillBar.Size = UDim2.fromOffset(204, 48)
    do
        local px, py = centerOffset(204, 48, -110, 0)
        pillBar.Position = clampToScreen(pillBar, px, py)
    end
    pillBar.BackgroundColor3 = BG_DARK
    pillBar.BackgroundTransparency = 0.06
    pillBar.BorderSizePixel = 0
    pillBar.ZIndex = 40
    addStroke(pillBar, 12, GREEN_MAIN, 1.4)
    applyGreenDeco4A(pillBar, 41)
    makeDragClamped(pillBar, pillBar)

    local farmBtn = Instance.new("TextButton", pillBar)
    farmBtn.Size = UDim2.fromOffset(124, 26)
    farmBtn.Position = UDim2.fromOffset(8, 15)
    farmBtn.BackgroundColor3 = BTN_IDLE
    farmBtn.BorderSizePixel = 0
    farmBtn.Text = "AUTO FARM"
    farmBtn.TextColor3 = GREEN_BRIGHT
    farmBtn.Font = Enum.Font.Arcade
    farmBtn.TextSize = 10
    farmBtn.AutoButtonColor = false
    farmBtn.ZIndex = 44
    corner(farmBtn, 7)
    local farmStroke = addStroke(farmBtn, 7, GREEN_MAIN, 0.9)
    attachButtonAnim(farmBtn)

    onFarmStateChanged = function(isOn)
        if isOn then
            TweenService:Create(farmBtn, TweenInfo.new(0.15), { BackgroundColor3 = GREEN_BTN_ACTIVE }):Play()
            TweenService:Create(farmStroke, TweenInfo.new(0.15), { Color = GREEN_BRIGHT }):Play()
            farmBtn.Text = "FARMING: ON"
            farmBtn.TextColor3 = Color3.new(1, 1, 1)
        else
            TweenService:Create(farmBtn, TweenInfo.new(0.15), { BackgroundColor3 = BTN_IDLE }):Play()
            TweenService:Create(farmStroke, TweenInfo.new(0.15), { Color = GREEN_MAIN }):Play()
            farmBtn.Text = "AUTO FARM"
            farmBtn.TextColor3 = GREEN_BRIGHT
        end
    end

    farmBtn.Activated:Connect(function()
        if running then stopFarming() else startFarming() end
    end)

    local btnGear = Instance.new("TextButton", pillBar)
    btnGear.Size = UDim2.fromOffset(27, 27)
    btnGear.Position = UDim2.new(1, -64, 0, 15)
    btnGear.BackgroundColor3 = BTN_IDLE
    btnGear.BorderSizePixel = 0
    btnGear.Text = "C"
    btnGear.TextColor3 = GREEN_MAIN
    btnGear.Font = Enum.Font.Arcade
    btnGear.TextSize = 10
    btnGear.AutoButtonColor = false
    btnGear.ZIndex = 44
    corner(btnGear, 7)
    addStroke(btnGear, 7, GREEN_MAIN, 0.85)
    attachButtonAnim(btnGear)
    btnGear.MouseButton1Click:Connect(function()
        settingsDesiredVisible = not settingsDesiredVisible
        settingsPanel.Visible = uiShown and settingsDesiredVisible
    end)

    local btnInfo = Instance.new("TextButton", pillBar)
    btnInfo.Size = UDim2.fromOffset(27, 27)
    btnInfo.Position = UDim2.new(1, -34, 0, 15)
    btnInfo.BackgroundColor3 = BTN_IDLE
    btnInfo.BorderSizePixel = 0
    btnInfo.Text = "I"
    btnInfo.TextColor3 = GREEN_BRIGHT
    btnInfo.Font = Enum.Font.Arcade
    btnInfo.TextSize = 10
    btnInfo.AutoButtonColor = false
    btnInfo.ZIndex = 44
    corner(btnInfo, 7)
    addStroke(btnInfo, 7, GREEN_BRIGHT, 0.85)
    attachButtonAnim(btnInfo)
    btnInfo.MouseButton1Click:Connect(function()
        infoDesiredVisible = not infoDesiredVisible
        infoPanel.Visible = uiShown and infoDesiredVisible
    end)

    -- Icon thu nhỏ 27x27 Xanh lá + Arcade + Animation
    local toggleIcon = Instance.new("TextButton")
    toggleIcon.Name = "MegaHackToggle"
    toggleIcon.Size = UDim2.fromOffset(27, 27)
    toggleIcon.BackgroundColor3 = BG_DARK
    toggleIcon.BorderSizePixel = 0
    toggleIcon.Text = ""
    toggleIcon.AutoButtonColor = false
    toggleIcon.ZIndex = 300
    toggleIcon.Parent = Gui
    toggleIcon.Position = clampToScreen(toggleIcon, 16, 170)
    addStroke(toggleIcon, 7, GREEN_MAIN, 1.5)
    attachButtonAnim(toggleIcon)

    local iconTxt = Instance.new("TextLabel", toggleIcon)
    iconTxt.Size = UDim2.new(1, -2, 0, 17)
    iconTxt.Position = UDim2.fromOffset(1, 3)
    iconTxt.BackgroundTransparency = 1
    iconTxt.Text = "MEGA\nHACK"
    iconTxt.TextColor3 = GREEN_BRIGHT
    iconTxt.Font = Enum.Font.Arcade
    iconTxt.TextSize = 6
    pcall(function() iconTxt.LineHeight = 0.9 end)
    iconTxt.ZIndex = 302

    local iconBar = Instance.new("Frame", toggleIcon)
    iconBar.Size = UDim2.fromOffset(15, 2)
    iconBar.Position = UDim2.new(0.5, -7.5, 0, 22)
    iconBar.BackgroundColor3 = GREEN_MAIN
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
                    iconBar.BackgroundColor3 = uiShown and GREEN_MAIN or Color3.fromRGB(255, 35, 35)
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

-- ==========================================
-- LOADING SCREEN MẪU 8 (FULL MÀN HÌNH XANH LÁ - 3S)
-- ==========================================
local function createLoadingScreen()
    pcall(function()
        local gui = Instance.new("ScreenGui", PlayerGui)
        gui.Name = "Loading_ChienDo"
        gui.ResetOnSpawn = false
        gui.IgnoreGuiInset = true
        gui.DisplayOrder = 2147483647

        local fullBg = Instance.new("Frame", gui)
        fullBg.Size = UDim2.fromScale(1, 1)
        fullBg.Position = UDim2.fromScale(0, 0)
        fullBg.BackgroundColor3 = BG_DARK
        fullBg.BackgroundTransparency = 0
        fullBg.BorderSizePixel = 0
        fullBg.ClipsDescendants = true
        fullBg.ZIndex = 10

        local outerFrame = Instance.new("Frame", fullBg)
        outerFrame.Size = UDim2.new(1, -16, 1, -16)
        outerFrame.Position = UDim2.fromOffset(8, 8)
        outerFrame.BackgroundTransparency = 1
        outerFrame.ZIndex = 13
        Instance.new("UICorner", outerFrame).CornerRadius = UDim.new(0, 12)
        local oStroke = Instance.new("UIStroke", outerFrame)
        oStroke.Color = GREEN_MAIN
        oStroke.Thickness = 2
        oStroke.Transparency = 0.1

        local innerFrame = Instance.new("Frame", fullBg)
        innerFrame.Size = UDim2.new(1, -28, 1, -28)
        innerFrame.Position = UDim2.fromOffset(14, 14)
        innerFrame.BackgroundTransparency = 1
        innerFrame.ZIndex = 13
        Instance.new("UICorner", innerFrame).CornerRadius = UDim.new(0, 10)
        local iStroke = Instance.new("UIStroke", innerFrame)
        iStroke.Color = GREEN_BRIGHT
        iStroke.Thickness = 1
        iStroke.Transparency = 0.55

        local leftShutter = Instance.new("Frame", fullBg)
        leftShutter.Size = UDim2.fromScale(0.5, 1)
        leftShutter.Position = UDim2.fromScale(0, 0)
        leftShutter.BackgroundColor3 = Color3.fromRGB(8, 18, 13)
        leftShutter.BorderSizePixel = 0
        leftShutter.ZIndex = 11
        local lsStroke = Instance.new("UIStroke", leftShutter)
        lsStroke.Color = GREEN_MAIN
        lsStroke.Thickness = 1.5
        lsStroke.Transparency = 0.3

        local rightShutter = Instance.new("Frame", fullBg)
        rightShutter.Size = UDim2.fromScale(0.5, 1)
        rightShutter.Position = UDim2.fromScale(0.5, 0)
        rightShutter.BackgroundColor3 = Color3.fromRGB(8, 18, 13)
        rightShutter.BorderSizePixel = 0
        rightShutter.ZIndex = 11
        local rsStroke = Instance.new("UIStroke", rightShutter)
        rsStroke.Color = GREEN_BRIGHT
        rsStroke.Thickness = 1.5
        rsStroke.Transparency = 0.3

        local centerHolder = Instance.new("Frame", fullBg)
        centerHolder.Size = UDim2.fromOffset(420, 190)
        centerHolder.Position = UDim2.new(0.5, -210, 0.5, -95)
        centerHolder.BackgroundColor3 = CARD_DARK
        centerHolder.BackgroundTransparency = 0.12
        centerHolder.BorderSizePixel = 0
        centerHolder.ZIndex = 20
        Instance.new("UICorner", centerHolder).CornerRadius = UDim.new(0, 14)
        local cStroke = Instance.new("UIStroke", centerHolder)
        cStroke.Color = GREEN_MAIN
        cStroke.Thickness = 1.8

        local leftTick = Instance.new("Frame", centerHolder)
        leftTick.Size = UDim2.fromOffset(18, 3)
        leftTick.Position = UDim2.new(0, 14, 1, -4)
        leftTick.BackgroundColor3 = GREEN_BRIGHT
        leftTick.BorderSizePixel = 0
        leftTick.ZIndex = 22
        Instance.new("UICorner", leftTick).CornerRadius = UDim.new(0, 2)

        local rightTick = Instance.new("Frame", centerHolder)
        rightTick.Size = UDim2.fromOffset(18, 3)
        rightTick.Position = UDim2.new(1, -32, 1, -4)
        rightTick.BackgroundColor3 = GREEN_BRIGHT
        rightTick.BorderSizePixel = 0
        rightTick.ZIndex = 22
        Instance.new("UICorner", rightTick).CornerRadius = UDim.new(0, 2)

        local tagLbl = Instance.new("TextLabel", centerHolder)
        tagLbl.Size = UDim2.new(1, -28, 0, 24)
        tagLbl.Position = UDim2.fromOffset(14, 16)
        tagLbl.BackgroundTransparency = 1
        tagLbl.Text = "08 • SPLIT SHUTTER REVEAL"
        tagLbl.TextColor3 = GREEN_BRIGHT
        tagLbl.Font = Enum.Font.Arcade
        tagLbl.TextSize = 12
        tagLbl.TextXAlignment = Enum.TextXAlignment.Left
        tagLbl.ZIndex = 25

        local mainLbl = Instance.new("TextLabel", centerHolder)
        mainLbl.Size = UDim2.new(1, -28, 0, 44)
        mainLbl.Position = UDim2.fromOffset(14, 48)
        mainLbl.BackgroundTransparency = 1
        mainLbl.Text = "OBBY FOR UGC • VIP PRO+"
        mainLbl.TextColor3 = Color3.new(1, 1, 1)
        mainLbl.Font = Enum.Font.Arcade
        mainLbl.TextSize = 18
        mainLbl.ZIndex = 25

        local pctLbl = Instance.new("TextLabel", centerHolder)
        pctLbl.Size = UDim2.new(1, -28, 0, 22)
        pctLbl.Position = UDim2.fromOffset(14, 98)
        pctLbl.BackgroundTransparency = 1
        pctLbl.Text = "INITIALIZING SYSTEM... 0%"
        pctLbl.TextColor3 = GREEN_MAIN
        pctLbl.Font = Enum.Font.Arcade
        pctLbl.TextSize = 11
        pctLbl.ZIndex = 25

        local barBg = Instance.new("Frame", centerHolder)
        barBg.Size = UDim2.new(1, -36, 0, 14)
        barBg.Position = UDim2.fromOffset(18, 134)
        barBg.BackgroundColor3 = BTN_IDLE
        barBg.BorderSizePixel = 0
        barBg.ZIndex = 25
        Instance.new("UICorner", barBg).CornerRadius = UDim.new(0, 6)
        local bStroke = Instance.new("UIStroke", barBg)
        bStroke.Color = GREEN_MAIN
        bStroke.Thickness = 1.1
        bStroke.Transparency = 0.25

        local barFill = Instance.new("Frame", barBg)
        barFill.Size = UDim2.new(0, 0, 1, 0)
        barFill.BackgroundColor3 = GREEN_MAIN
        barFill.BorderSizePixel = 0
        barFill.ZIndex = 26
        Instance.new("UICorner", barFill).CornerRadius = UDim.new(0, 6)

        local footerLbl = Instance.new("TextLabel", fullBg)
        footerLbl.Size = UDim2.new(1, 0, 0, 20)
        footerLbl.Position = UDim2.new(0, 0, 1, -34)
        footerLbl.BackgroundTransparency = 1
        footerLbl.Text = "OWNER TIKTOK : CHIENDO_NOT_CHIENDO"
        footerLbl.TextColor3 = Color3.fromRGB(130, 210, 165)
        footerLbl.Font = Enum.Font.Arcade
        footerLbl.TextSize = 10
        footerLbl.ZIndex = 25

        TweenService:Create(barFill, TweenInfo.new(2.7, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
            Size = UDim2.new(1, 0, 1, 0)
        }):Play()

        task.spawn(function()
            local startT = tick()
            while gui and gui.Parent do
                local p = math.clamp(math.floor(((tick() - startT) / 2.7) * 100), 0, 100)
                pctLbl.Text = "INITIALIZING SYSTEM... " .. tostring(p) .. "%"
                if p >= 100 then break end
                task.wait(0.05)
            end
        end)

        task.wait(2.7)
        if not gui or not gui.Parent then return end

        TweenService:Create(leftShutter, TweenInfo.new(0.28, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
            Position = UDim2.fromScale(-0.5, 0)
        }):Play()
        TweenService:Create(rightShutter, TweenInfo.new(0.28, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
            Position = UDim2.fromScale(1, 0)
        }):Play()
        TweenService:Create(centerHolder, TweenInfo.new(0.22, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
            BackgroundTransparency = 1
        }):Play()
        TweenService:Create(fullBg, TweenInfo.new(0.26, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
            BackgroundTransparency = 1
        }):Play()

        task.wait(0.3)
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
