-- ═══════════════════════════════════════════════════════════
-- VexVoid — Auto-Grab
-- AutoGrab ON → clic automático en el botón de agarre
-- SIN hookfunction, SIN keypress, SIN bypass de waits
-- ═══════════════════════════════════════════════════════════

(function()
    -- ─── Servicios ───
    local Players = game:GetService("Players")
    local RunService = game:GetService("RunService")
    local player = Players.LocalPlayer
    local playerGui = player:WaitForChild("PlayerGui")

    -- ─── Config ───
    local AUTOGRAB_INTERVAL = 0.45  -- clic automático
    local SCAN_CACHE_TIME   = 0.25  -- throttle de escaneo de botones
    local MAX_ERRORS        = 5

    -- ─── Reparar waits corruptos de versiones anteriores ───
    local genv = (typeof(getgenv) == "function" and getgenv()) or _G
    if genv.__SpeedAnim_OrigWait then
        pcall(function() task.wait = genv.__SpeedAnim_OrigWait end)
    end
    if genv.__SpeedAnim_OrigWait2 then
        pcall(function() wait = genv.__SpeedAnim_OrigWait2 end)
    end

    -- ─── Estado ───
    local autoGrabOn     = false
    local statusRef      = nil
    local autoGrabConn   = nil
    local animGlowConn   = nil
    local errors         = 0
    local lastAutoGrab   = 0
    local lastScan       = 0
    local cachedGrabBtn  = nil

    -- ═══════════════════════════════════════════════════
    -- UTILIDADES
    -- ═══════════════════════════════════════════════════
    local function safeStep(fn)
        local ok, err = pcall(fn)
        if ok then
            errors = 0
        else
            errors = errors + 1
            warn("[VexVoid] " .. tostring(err))
            if errors >= MAX_ERRORS then
                autoGrabOn = false
                if statusRef and statusRef.Parent then
                    statusRef.Text = "🛑 OFF (errores)"
                end
            end
        end
    end

    -- ═══════════════════════════════════════════════════
    -- BUSCAR BOTÓN DE AGARRE (con caché + throttle)
    -- ═══════════════════════════════════════════════════
    local GRAB_KEYWORDS = {
        "agarra", "agarrar", "agarre", "grab", "grip",
        "hold", "catch", "toma", "tomar"
    }

    local function isGrabButton(obj)
        if not (obj:IsA("TextButton") or obj:IsA("ImageButton")) then
            return false
        end
        if not obj.Visible or not obj.Active then
            return false
        end
        local txt = ""
        pcall(function()
            if obj:IsA("TextButton") then
                txt = string.lower(obj.Text or "")
            end
        end)
        local name = string.lower(obj.Name or "")
        for _, kw in ipairs(GRAB_KEYWORDS) do
            if string.find(txt, kw, 1, true) or string.find(name, kw, 1, true) then
                return true
            end
        end
        return false
    end

    local function findGrabButton()
        if cachedGrabBtn and cachedGrabBtn.Parent and cachedGrabBtn.Visible then
            return cachedGrabBtn
        end
        cachedGrabBtn = nil

        local now = tick()
        if now - lastScan < SCAN_CACHE_TIME then
            return nil
        end
        lastScan = now

        local found = nil
        pcall(function()
            for _, desc in ipairs(playerGui:GetDescendants()) do
                if isGrabButton(desc) then
                    found = desc
                    break
                end
            end
        end)

        cachedGrabBtn = found
        return found
    end

    -- ═══════════════════════════════════════════════════
    -- DISPARAR CLIC EN EL BOTÓN DE AGARRE
    -- ═══════════════════════════════════════════════════
    local function fireGrabButton(btn)
        if not btn or not btn.Parent then return end
        if typeof(firesignal) == "function" then
            pcall(function()
                firesignal(btn.Activated)
            end)
            pcall(function()
                if btn:IsA("TextButton") or btn:IsA("ImageButton") then
                    firesignal(btn.MouseButton1Click)
                end
            end)
            return
        end
        pcall(function()
            btn:Activate()
        end)
    end

    -- ═══════════════════════════════════════════════════
    -- INICIAR / DETENER AUTO-GRAB
    -- ═══════════════════════════════════════════════════
    local function startAutoGrab()
        pcall(function()
            if autoGrabConn then autoGrabConn:Disconnect() end
            autoGrabConn = RunService.Heartbeat:Connect(function()
                if not autoGrabOn then return end
                local now = tick()
                if now - lastAutoGrab < AUTOGRAB_INTERVAL then return end
                lastAutoGrab = now

                local btn = findGrabButton()
                if btn then
                    fireGrabButton(btn)
                end
            end)
        end)
    end

    local function stopAutoGrab()
        pcall(function()
            if autoGrabConn then
                autoGrabConn:Disconnect()
                autoGrabConn = nil
            end
        end)
        cachedGrabBtn = nil
    end

    -- ═══════════════════════════════════════════════════
    -- GUI: VexVoid (Solo Auto-Grab + Efectos de Color)
    -- ═══════════════════════════════════════════════════
    local gui = Instance.new("ScreenGui", playerGui)
    gui.Name = "VexVoidGui"
    gui.ResetOnSpawn = false

    -- Ícono / Contenedor principal (borde violeta pulsante)
    local frame = Instance.new("Frame", gui)
    frame.Size = UDim2.new(0.15, 0, 0.15, 0)
    frame.Position = UDim2.new(0.83, 0, 0.38, 0)
    frame.BackgroundColor3 = Color3.fromRGB(16, 12, 24)
    frame.Active = true
    frame.Draggable = true

    local frameCorner = Instance.new("UICorner", frame)
    frameCorner.CornerRadius = UDim.new(0, 8)

    local frameStroke = Instance.new("UIStroke", frame)
    frameStroke.Thickness = 2.5
    frameStroke.Color = Color3.fromRGB(170, 50, 255)

    -- Título superior: "VexVoid" (transición brillante violeta <-> blanco)
    statusRef = Instance.new("TextLabel", frame)
    statusRef.Size = UDim2.new(0.9, 0, 0.32, 0)
    statusRef.Position = UDim2.new(0.05, 0, 0.08, 0)
    statusRef.Text = "VexVoid"
    statusRef.Font = Enum.Font.GothamBold
    statusRef.TextColor3 = Color3.fromRGB(180, 60, 255)
    statusRef.BackgroundTransparency = 0.4
    statusRef.BackgroundColor3 = Color3.fromRGB(28, 20, 42)
    statusRef.TextScaled = true

    local titleCorner = Instance.new("UICorner", statusRef)
    titleCorner.CornerRadius = UDim.new(0, 6)

    -- Botón único: Auto-Grab
    local btnAutoGrab = Instance.new("TextButton", frame)
    btnAutoGrab.Size = UDim2.new(0.85, 0, 0.44, 0)
    btnAutoGrab.Position = UDim2.new(0.075, 0, 0.46, 0)
    btnAutoGrab.Text = "✊ Auto-Grab OFF"
    btnAutoGrab.Font = Enum.Font.GothamBold
    btnAutoGrab.TextColor3 = Color3.fromRGB(180, 60, 255)
    btnAutoGrab.BackgroundColor3 = Color3.fromRGB(35, 25, 50)
    btnAutoGrab.TextScaled = true

    local btnCorner = Instance.new("UICorner", btnAutoGrab)
    btnCorner.CornerRadius = UDim.new(0, 6)

    local btnStroke = Instance.new("UIStroke", btnAutoGrab)
    btnStroke.Thickness = 1.5
    btnStroke.Color = Color3.fromRGB(160, 40, 255)

    -- ═══════════════════════════════════════════════════
    -- BUCLE DE ANIMACIÓN DE COLORES PULSANTES
    -- ═══════════════════════════════════════════════════
    local VIOLET_BRIGHT = Color3.fromRGB(175, 45, 255)
    local VIOLET_DEEP   = Color3.fromRGB(95, 15, 175)
    local WHITE_BRIGHT  = Color3.fromRGB(255, 255, 255)

    animGlowConn = RunService.RenderStepped:Connect(function()
        if not gui or not gui.Parent then
            if animGlowConn then animGlowConn:Disconnect() end
            return
        end

        local t = tick()
        -- Onda suave entre 0 y 1
        local waveTitle = (math.sin(t * 3.5) + 1) / 2
        local wavePulse = (math.sin(t * 5.0) + 1) / 2

        -- 1. Título "VexVoid": cambia de violeta brillante a blanco y vuelve a violeta
        statusRef.TextColor3 = VIOLET_BRIGHT:Lerp(WHITE_BRIGHT, waveTitle)

        -- 2. Ícono / Borde principal: violeta pulsante y brillante
        frameStroke.Color = VIOLET_DEEP:Lerp(VIOLET_BRIGHT, wavePulse)
        frameStroke.Thickness = 2 + (wavePulse * 1.5)

        -- 3. Texto y borde del botón Auto-Grab según su estado
        if autoGrabOn then
            -- Prendido: letras blanco brillante fijo
            btnAutoGrab.TextColor3 = WHITE_BRIGHT
            btnStroke.Color = WHITE_BRIGHT:Lerp(VIOLET_BRIGHT, wavePulse * 0.4)
        else
            -- Apagado: letras en violeta y blanco pulsante
            btnAutoGrab.TextColor3 = VIOLET_BRIGHT:Lerp(WHITE_BRIGHT, wavePulse)
            btnStroke.Color = VIOLET_DEEP:Lerp(VIOLET_BRIGHT, wavePulse)
        end
    end)

    -- ═══════════════════════════════════════════════════
    -- CONEXIONES
    -- ═══════════════════════════════════════════════════
    btnAutoGrab.MouseButton1Click:Connect(function()
        autoGrabOn = not autoGrabOn
        if autoGrabOn then
            btnAutoGrab.Text = "✊ Auto-Grab ON"
            btnAutoGrab.BackgroundColor3 = Color3.fromRGB(120, 25, 200)
            safeStep(startAutoGrab)
        else
            btnAutoGrab.Text = "✊ Auto-Grab OFF"
            btnAutoGrab.BackgroundColor3 = Color3.fromRGB(35, 25, 50)
            safeStep(stopAutoGrab)
        end
    end)

    player.CharacterAdded:Connect(function()
        if autoGrabOn then
            cachedGrabBtn = nil
        end
    end)

    player.CharacterRemoving:Connect(function()
        cachedGrabBtn = nil
    end)

    print("✅ VexVoid — Auto-Grab cargado")
end)()
