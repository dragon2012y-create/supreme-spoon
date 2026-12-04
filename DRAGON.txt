-- ระบบคีย์ (ต้องใส่คีย์ถูกก่อน สคริปต์จึงจะทำงานต่อ)
local CorrectKey = "DRAGON56"

-- วางลิงก์ raw ของภาพ dragon_key_bg.png ตรงนี้
local BackgroundURL = "https://raw.githubusercontent.com/yuthupximelsrangchxng-coder/effective-train/refs/heads/main/dragon_key_bg.png"

-- แจ้งเตือนของ Roblox ใช้แสดง error
local function Notify(text)
	pcall(function()
		game:GetService("StarterGui"):SetCore("SendNotification", {
			Title = "DRAGON HUB",
			Text = text,
			Duration = 15,
		})
	end)
	warn("[DRAGON HUB] " .. text)
end

local function RequireKey()
	local TweenService = game:GetService("TweenService")

	local White = Color3.new(1, 1, 1)
	local Gray = Color3.fromRGB(150, 140, 170)
	local Purple = Color3.fromRGB(150, 40, 255)
	local Dark = Color3.fromRGB(14, 6, 24)
	local Red = Color3.fromRGB(255, 80, 100)
	local Green = Color3.fromRGB(80, 255, 160)

	local function Tween(object, time, props, style)
		local tween = TweenService:Create(object, TweenInfo.new(time, style or Enum.EasingStyle.Quint, Enum.EasingDirection.Out), props)
		tween:Play()
		return tween
	end

	local function New(class, props, radius)
		local object = Instance.new(class)
		if object:IsA("GuiObject") then
			object.BorderSizePixel = 0
		end
		for name, value in pairs(props) do
			if name ~= "Parent" then
				object[name] = value
			end
		end
		if radius then
			local corner = Instance.new("UICorner")
			corner.CornerRadius = UDim.new(0, radius)
			corner.Parent = object
		end
		object.Parent = props.Parent
		return object
	end

	-- โหลดภาพพื้นหลัง
	local function LoadBackground()
		local getAsset = getcustomasset or getsynasset
		if not (getAsset and writefile) then
			return nil, "ตัวรันนี้โหลดภาพจากลิงก์ไม่ได้"
		end
		local ok, result = pcall(function()
			local data = game:HttpGet(BackgroundURL)
			assert(data:sub(2, 4) == "PNG", "ลิงก์ภาพไม่ถูกต้อง")
			writefile("dragon_key_bg.png", data)
			return getAsset("dragon_key_bg.png")
		end)
		if ok then
			return result
		end
		return nil, tostring(result)
	end

	local background, problem = LoadBackground()
	if not background then
		Notify("โหลดภาพไม่ได้: " .. problem)
	end

	local Gui = New("ScreenGui", {
		Name = "KeyGate",
		ResetOnSpawn = false,
		IgnoreGuiInset = true,
		DisplayOrder = 999,
		ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
	})

	local parented = pcall(function()
		local player = game:GetService("Players").LocalPlayer
		Gui.Parent = player:WaitForChild("PlayerGui", 5)
	end)
	if not parented or not Gui.Parent then
		Gui.Parent = (gethui and gethui()) or game:GetService("CoreGui")
	end

	local Dim = New("Frame", {
		Size = UDim2.fromScale(1, 1),
		BackgroundColor3 = Color3.fromRGB(5, 0, 12),
		BackgroundTransparency = 1,
		Active = true,
		Parent = Gui,
	})

	local Card = New("ImageLabel", {
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromScale(0.5, 0.5),
		Size = UDim2.fromScale(1, 1),
		BackgroundColor3 = Dark,
		Image = background or "",
		ClipsDescendants = true,
		Parent = Gui,
	})
	New("UIAspectRatioConstraint", { AspectRatio = 1672 / 941, Parent = Card })
	local Scale = New("UIScale", { Scale = 0.8, Parent = Card })

	-- ตำแหน่งอ้างอิงจากพิกเซลของภาพต้นฉบับ (1672 x 941)
	local function Area(x1, y1, x2, y2)
		return UDim2.fromScale(x1 / 1672, y1 / 941), UDim2.fromScale((x2 - x1) / 1672, (y2 - y1) / 941)
	end

	local function Text(class, x1, y1, x2, y2, text, extra)
		local position, size = Area(x1, y1, x2, y2)
		local props = {
			Position = position,
			Size = size,
			BackgroundTransparency = 1,
			Text = text,
			TextColor3 = White,
			TextScaled = true,
			Font = Enum.Font.GothamBold,
			ZIndex = 3,
			Parent = Card,
		}
		for name, value in pairs(extra or {}) do
			props[name] = value
		end
		return New(class, props)
	end

	if not background then
		Text("TextLabel", 740, 150, 1380, 360, "DRAGON HUB")
	end

	local Status = Text("TextLabel", 820, 436, 1310, 478, "กรุณาใส่คีย์ไอ่สัส")
	Text("TextLabel", 1370, 852, 1600, 886, "ผู้สร้างสคริปต์นี้")
	Text("TextLabel", 1355, 886, 1615, 916, "คุณธีระพัฒน์")

	local Box = Text("TextBox", 650, 540, 1350, 592, "", {
		PlaceholderText = "ใส่คีย์ที่นี่...",
		PlaceholderColor3 = Gray,
		TextXAlignment = Enum.TextXAlignment.Left,
		Font = Enum.Font.GothamMedium,
		ClearTextOnFocus = false,
		ClipsDescendants = true,
		BackgroundColor3 = Dark,
		BackgroundTransparency = background and 1 or 0,
	})

	-- ปุ่มโปร่งใสวางทับปุ่มในภาพ มีแสงวาบเมื่อกด
	local function Button(x1, y1, x2, y2, fallback)
		local position, size = Area(x1, y1, x2, y2)
		local button = New("TextButton", {
			Position = position,
			Size = size,
			BackgroundColor3 = background and White or Purple,
			BackgroundTransparency = background and 1 or 0,
			AutoButtonColor = false,
			Text = background and "" or fallback,
			TextColor3 = White,
			TextScaled = true,
			Font = Enum.Font.GothamBold,
			ZIndex = 4,
			Parent = Card,
		}, 8)
		local function Light(value)
			if background then
				Tween(button, 0.2, { BackgroundTransparency = value })
			end
		end
		button.MouseEnter:Connect(function() Light(0.92) end)
		button.MouseLeave:Connect(function() Light(1) end)
		button.MouseButton1Down:Connect(function() Light(0.75) end)
		button.MouseButton1Up:Connect(function() Light(1) end)
		return button
	end

	local Confirm = Button(560, 662, 1300, 756, "ยืนยันคีย์")
	local Close = Button(660, 792, 1180, 878, "ปิด")
	local CloseX = Button(1540, 36, 1638, 102, "X")

	-- แสงเรืองกะพริบรอบปุ่มยืนยัน
	local glowPosition, glowSize = Area(560, 662, 1300, 756)
	local GlowFrame = New("Frame", {
		Position = glowPosition,
		Size = glowSize,
		BackgroundTransparency = 1,
		ZIndex = 2,
		Parent = Card,
	}, 8)
	local Glow = New("UIStroke", { Color = Purple, Thickness = 3, Transparency = 0.9, Parent = GlowFrame })
	TweenService:Create(Glow, TweenInfo.new(1.2, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut, -1, true), { Transparency = 0.25 }):Play()

	-- ละอองไฟสีม่วงลอยขึ้น
	local random = Random.new()
	for i = 1, 22 do
		local x = random:NextNumber(0, 1)
		local size = random:NextInteger(2, 5)
		local dot = New("Frame", {
			Position = UDim2.fromScale(x, 1.03),
			Size = UDim2.fromOffset(size, size),
			BackgroundColor3 = Color3.fromRGB(200, 130, 255),
			BackgroundTransparency = 0.2,
			ZIndex = 2,
			Parent = Card,
		}, 5)
		TweenService:Create(dot, TweenInfo.new(random:NextNumber(3, 7), Enum.EasingStyle.Linear, Enum.EasingDirection.Out, -1, false, random:NextNumber(0, 4)), {
			Position = UDim2.fromScale(x + random:NextNumber(-0.1, 0.1), random:NextNumber(0.1, 0.5)),
			BackgroundTransparency = 1,
		}):Play()
	end

	local trackPosition, trackSize = Area(560, 916, 1300, 928)
	local Track = New("Frame", {
		Position = trackPosition,
		Size = trackSize,
		BackgroundColor3 = Dark,
		Visible = false,
		ZIndex = 5,
		Parent = Card,
	}, 4)
	local Fill = New("Frame", {
		Size = UDim2.fromScale(0, 1),
		BackgroundColor3 = Color3.fromRGB(190, 100, 255),
		ZIndex = 6,
		Parent = Track,
	}, 4)

	local Done = Instance.new("BindableEvent")
	local busy = false

	local function SetStatus(text, color)
		Tween(Status, 0.12, { TextTransparency = 1 }).Completed:Wait()
		Status.Text = text
		Status.TextColor3 = color
		Tween(Status, 0.25, { TextTransparency = 0 })
	end

	local function Submit()
		if busy then return end
		busy = true

		local input = Box.Text:gsub("%s+", "")
		if input == CorrectKey then
			Box.TextEditable = false
			SetStatus("ถูกต้องไอ่ควย", Green)
			Track.Visible = true
			Tween(Fill, 1.2, { Size = UDim2.fromScale(1, 1) }, Enum.EasingStyle.Sine).Completed:Wait()
			Done:Fire(true)
		else
			SetStatus(input == "" and "ยังไม่ได้ใส่คีย์" or "คีย์ผิดไอ่เหี้ย", Red)
			for _, offset in ipairs({ -14, 12, -9, 6, -3, 0 }) do
				Tween(Card, 0.05, { Position = UDim2.new(0.5, offset, 0.5, 0) }, Enum.EasingStyle.Sine).Completed:Wait()
			end
			busy = false
		end
	end

	local function Cancel()
		if busy then return end
		busy = true
		Done:Fire(false)
	end

	Box.FocusLost:Connect(function(enterPressed)
		if enterPressed then
			Submit()
		end
	end)
	Confirm.Activated:Connect(Submit)
	Close.Activated:Connect(Cancel)
	CloseX.Activated:Connect(Cancel)

	Tween(Dim, 0.4, { BackgroundTransparency = 0.15 })
	Tween(Scale, 0.55, { Scale = 1 }, Enum.EasingStyle.Back)

	local passed = Done.Event:Wait()

	Tween(Dim, 0.35, { BackgroundTransparency = 1 })
	Tween(Scale, 0.3, { Scale = 0 }).Completed:Wait()

	Done:Destroy()
	Gui:Destroy()
	return passed
end

local ok, result = pcall(RequireKey)
if not ok then
	Notify("หน้าคีย์ error: " .. tostring(result))
	return
end
if not result then
	return
end

local repo = "https://raw.githubusercontent.com/deividcomsono/Obsidian/main/"
local Library = loadstring(game:HttpGet(repo .. "Library.lua"))()

local Options = Library.Options
local Toggles = Library.Toggles

local Window = Library:CreateWindow({
	Title = "mspaint",
	Footer = "version: example",
	Icon = 95816097006870,
	NotifySide = "Right",
	ShowCustomCursor = false,
})

local Tabs = {
	Main = Window:AddTab("ผู้เล่น", "user"),
	Aura = Window:AddTab("ออร่าผู้เล่น", "sparkles"),
}

-- ========================= ฟังก์ชันหน้า "ผู้เล่น" (แบ่ง 2 ฝั่ง) =========================
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local LocalPlayer = Players.LocalPlayer

-- ใส่ลิงก์ raw ของรูปเม้าท์ (png พื้นหลังโปร่งใส) ตรงนี้ ถ้าไม่ใส่จะใช้ลูกศรสำรองแทน
-- แนะนำรูปสีขาว/เทาอ่อน เพราะสีจะถูกคูณทับด้วยสีรุ้ง
local CursorURL = ""

-- ฝั่งซ้าย: วิ่งเร็ว
local LeftBox = Tabs.Main:AddLeftGroupbox("วิ่งเร็ว", "zap")

LeftBox:AddToggle("FastRun", {
	Text = "วิ่งเร็ว",
	Default = false,
})

LeftBox:AddInput("RunSpeed", {
	Text = "ความเร็ว",
	Default = "50",
	Numeric = true,
	Finished = false,
	Placeholder = "พิมพ์ตัวเลข เช่น 50",
})

LeftBox:AddLabel("ค่าปกติของเกมคือ 16 (ใส่ได้ 1 - 500)", true)

local DefaultSpeed, speedWasOn = 16, false
RunService.Heartbeat:Connect(function()
	local char = LocalPlayer.Character
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	if not hum then return end
	if Toggles.FastRun.Value then
		if not speedWasOn then
			DefaultSpeed = hum.WalkSpeed
			speedWasOn = true
		end
		hum.WalkSpeed = math.clamp(tonumber(Options.RunSpeed.Value) or 16, 1, 500)
	elseif speedWasOn then
		speedWasOn = false
		hum.WalkSpeed = DefaultSpeed
	end
end)

-- ฝั่งซ้าย: กระโดดไม่จำกัด
local JumpBox = Tabs.Main:AddLeftGroupbox("กระโดดไม่จำกัด", "chevrons-up")
JumpBox:AddToggle("InfJump", { Text = "กระโดดไม่จำกัด", Default = false })

local jumpRequestConn = UserInputService.JumpRequest:Connect(function()
	if not Toggles.InfJump.Value then return end
	local char = LocalPlayer.Character
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	if hum and hum.Health > 0 then
		hum:ChangeState(Enum.HumanoidStateType.Jumping)
	end
end)

-- ฝั่งซ้าย: เดินทะลุ
local NoclipBox = Tabs.Main:AddLeftGroupbox("เดินทะลุ", "ghost")
NoclipBox:AddToggle("Noclip", { Text = "เดินทะลุ", Default = false })

local noclipParts = {}
local noclipConn = RunService.Stepped:Connect(function()
	local char = LocalPlayer.Character
	if Toggles.Noclip.Value and char then
		for _, part in ipairs(char:GetDescendants()) do
			if part:IsA("BasePart") and part.CanCollide then
				noclipParts[part] = true
				part.CanCollide = false
			end
		end
	elseif next(noclipParts) then
		for part in pairs(noclipParts) do
			if part.Parent then part.CanCollide = true end
		end
		table.clear(noclipParts)
	end
end)

-- ฝั่งซ้าย: บิน
local FlyBox = Tabs.Main:AddLeftGroupbox("บิน", "plane")
FlyBox:AddToggle("Fly", { Text = "บิน", Default = false })
FlyBox:AddInput("FlySpeed", {
	Text = "ความเร็วบิน",
	Default = "50",
	Numeric = true,
	Finished = false,
	Placeholder = "พิมพ์ตัวเลข เช่น 50",
})
FlyBox:AddLabel("ขยับจอยเพื่อบินไปทางที่กล้องมอง / กดกระโดดค้างเพื่อขึ้น (คอม: Space ขึ้น, Shift ลง)", true)

local flyBV, flyBG
local function StopFly()
	if flyBV then flyBV:Destroy() flyBV = nil end
	if flyBG then flyBG:Destroy() flyBG = nil end
end

local flyConn = RunService.RenderStepped:Connect(function()
	local char = LocalPlayer.Character
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	local root = char and char:FindFirstChild("HumanoidRootPart")
	if not (Toggles.Fly.Value and hum and root and hum.Health > 0) then
		StopFly()
		return
	end
	if not (flyBV and flyBV.Parent == root) then
		StopFly()
		flyBV = Instance.new("BodyVelocity")
		flyBV.MaxForce = Vector3.new(1e9, 1e9, 1e9)
		flyBV.Velocity = Vector3.zero
		flyBV.Parent = root
		flyBG = Instance.new("BodyGyro")
		flyBG.MaxTorque = Vector3.new(1e9, 1e9, 1e9)
		flyBG.P = 1e4
		flyBG.CFrame = root.CFrame
		flyBG.Parent = root
	end

	local cam = workspace.CurrentCamera
	local speed = math.clamp(tonumber(Options.FlySpeed.Value) or 50, 1, 500)
	local dir = Vector3.zero
	local move = hum.MoveDirection
	if move.Magnitude > 0 then
		local l = cam.CFrame:VectorToObjectSpace(move)
		local flat = Vector3.new(l.X, 0, l.Z)
		if flat.Magnitude > 0 then
			flat = flat.Unit
			dir = cam.CFrame.RightVector * flat.X + cam.CFrame.LookVector * -flat.Z
		end
	end
	local up = 0
	if UserInputService:IsKeyDown(Enum.KeyCode.Space) or hum.Jump then up += 1 end
	if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) then up -= 1 end

	flyBV.Velocity = dir * speed + Vector3.new(0, up * speed, 0)
	local look = cam.CFrame.LookVector
	local flatLook = Vector3.new(look.X, 0, look.Z)
	if flatLook.Magnitude > 0 then
		flyBG.CFrame = CFrame.new(root.Position, root.Position + flatLook)
	end
end)

-- ฝั่งซ้าย: มอง
local LookBox = Tabs.Main:AddLeftGroupbox("มอง", "eye")

-- ========================= มอง (ESP กรอบสี่เหลี่ยมรอบผู้เล่น) =========================
LookBox:AddToggle("ESPOn", { Text = "มองผู้เล่น (กรอบสี่เหลี่ยม)", Default = false })

LookBox:AddToggle("ESPRainbow", { Text = "สีรุ้ง (ไล่สีอัตโนมัติ)", Default = false })
	:AddColorPicker("ESPColor", { Default = Color3.fromRGB(255, 255, 255), Title = "สีกรอบ (เลือกได้ทุกสี)" })

LookBox:AddSlider("ESPRainbowSpeed", {
	Text = "ความเร็วเปลี่ยนสีรุ้ง",
	Default = 3, Min = 1, Max = 10, Rounding = 1,
})

LookBox:AddSlider("ESPThickness", {
	Text = "ความหนากรอบ",
	Default = 2, Min = 1, Max = 6, Rounding = 0, Suffix = " px",
})

LookBox:AddToggle("ESPNames", { Text = "แสดงชื่อ", Default = true })
LookBox:AddToggle("ESPDistance", { Text = "แสดงระยะ", Default = true })
LookBox:AddToggle("ESPTeamCheck", { Text = "ไม่แสดงเพื่อนร่วมทีม", Default = false })

LookBox:AddSlider("ESPMaxDist", {
	Text = "ระยะมองไกลสุด",
	Default = 2000, Min = 50, Max = 5000, Rounding = 0, Suffix = " stud",
})

local ESPGui = Instance.new("ScreenGui")
ESPGui.Name = "DragonESP"
ESPGui.IgnoreGuiInset = true
ESPGui.ResetOnSpawn = false
ESPGui.DisplayOrder = 2147483640
ESPGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
if not pcall(function() ESPGui.Parent = (gethui and gethui()) or game:GetService("CoreGui") end) then
	ESPGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
end

local ESPBoxes = {} -- [player] = { holder, outline, outlineStroke, box, boxStroke, label }

local function ESPCreate(plr)
	local holder = Instance.new("Frame")
	holder.BackgroundTransparency = 1
	holder.BorderSizePixel = 0
	holder.Visible = false
	holder.Parent = ESPGui

	-- กรอบสี
	local box = Instance.new("Frame")
	box.BackgroundTransparency = 1
	box.BorderSizePixel = 0
	box.Size = UDim2.fromScale(1, 1)
	box.ZIndex = 2
	box.Parent = holder
	local boxStroke = Instance.new("UIStroke")
	boxStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
	boxStroke.LineJoinMode = Enum.LineJoinMode.Miter
	boxStroke.Thickness = 2
	boxStroke.Parent = box

	local label = Instance.new("TextLabel")
	label.BackgroundTransparency = 1
	label.AnchorPoint = Vector2.new(0.5, 1)
	label.Position = UDim2.new(0.5, 0, 0, -6)
	label.Size = UDim2.fromOffset(220, 16)
	label.Font = Enum.Font.GothamBold
	label.TextSize = 13
	label.TextStrokeTransparency = 0
	label.TextStrokeColor3 = Color3.new(0, 0, 0)
	label.ZIndex = 3
	label.Parent = holder

	ESPBoxes[plr] = {
		holder = holder,
		boxStroke = boxStroke, label = label,
	}
end

local function ESPRemove(plr)
	local item = ESPBoxes[plr]
	if item then
		item.holder:Destroy()
		ESPBoxes[plr] = nil
	end
end

local espHue, espWasOn = 0, false
local espAddedConn = Players.PlayerRemoving:Connect(ESPRemove)

local espConn = RunService.RenderStepped:Connect(function(dt)
	local on = Toggles.ESPOn.Value
	if not on then
		if espWasOn then
			espWasOn = false
			for _, item in pairs(ESPBoxes) do item.holder.Visible = false end
		end
		return
	end
	espWasOn = true

	local cam = workspace.CurrentCamera
	if not cam then return end

	-- สี: รุ้ง หรือสีที่เลือก
	local color
	if Toggles.ESPRainbow.Value then
		espHue = (espHue + dt * 0.1 * Options.ESPRainbowSpeed.Value) % 1
		color = Color3.fromHSV(espHue, 1, 1)
	else
		color = Options.ESPColor.Value
	end

	local thickness = Options.ESPThickness.Value
	local maxDist = Options.ESPMaxDist.Value
	local showNames = Toggles.ESPNames.Value
	local showDist = Toggles.ESPDistance.Value
	local teamCheck = Toggles.ESPTeamCheck.Value
	local camPos = cam.CFrame.Position

	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer then
			local item = ESPBoxes[plr]
			if not item then
				ESPCreate(plr)
				item = ESPBoxes[plr]
			end

			local visible = false
			pcall(function()
				if teamCheck and plr.Team ~= nil and plr.Team == LocalPlayer.Team then return end

				local char = plr.Character
				local hum = char and char:FindFirstChildOfClass("Humanoid")
				if not (char and hum and hum.Health > 0) then return end

				local cf, size = char:GetBoundingBox()
				local dist = (cf.Position - camPos).Magnitude
				if dist > maxDist then return end

				local top, topOn = cam:WorldToViewportPoint(cf.Position + Vector3.new(0, size.Y / 2, 0))
				local bottom, bottomOn = cam:WorldToViewportPoint(cf.Position - Vector3.new(0, size.Y / 2, 0))
				if top.Z <= 0 or bottom.Z <= 0 then return end

				local height = math.abs(bottom.Y - top.Y)
				local width = height * 0.55
				if height < 2 then return end

				local cx = (top.X + bottom.X) / 2
				local cy = (top.Y + bottom.Y) / 2

				-- ไม่แสดงถ้าอยู่นอกจอทั้งหมด
				if not (topOn or bottomOn) and (cx < -width or cx > cam.ViewportSize.X + width) then return end

				item.holder.Position = UDim2.fromOffset(math.floor(cx - width / 2), math.floor(cy - height / 2))
				item.holder.Size = UDim2.fromOffset(math.floor(width), math.floor(height))
				item.boxStroke.Color = color
				item.boxStroke.Thickness = thickness

				local text = ""
				if showNames then text = plr.DisplayName end
				if showDist then
					text = (text ~= "" and (text .. " ") or "") .. "[" .. math.floor(dist) .. "]"
				end
				item.label.Text = text
				item.label.TextColor3 = color
				item.label.Visible = text ~= ""

				visible = true
			end)
			item.holder.Visible = visible
		end
	end
end)

Library:OnUnload(function()
	espConn:Disconnect()
	espAddedConn:Disconnect()
	ESPGui:Destroy()
end)
-- ==========================================================================

-- ฝั่งขวา: เม้าท์หลายสี ปรับขนาดได้
local RightBox = Tabs.Main:AddRightGroupbox("เม้าท์", "mouse-pointer")

RightBox:AddToggle("CursorOn", { Text = "เปิดเม้าท์พิเศษ", Default = false })

RightBox:AddToggle("CursorRainbow", { Text = "สีหลายสี (ไล่สีรุ้ง)", Default = true })
	:AddColorPicker("CursorColor", { Default = Color3.fromRGB(150, 40, 255), Title = "สีเม้าท์ (เมื่อปิดไล่สี)" })

RightBox:AddSlider("CursorSize", {
	Text = "ขนาดเม้าท์",
	Default = 32, Min = 12, Max = 150, Rounding = 0, Suffix = " px",
})

RightBox:AddSlider("CursorRainbowSpeed", {
	Text = "ความเร็วเปลี่ยนสี",
	Default = 3, Min = 1, Max = 10, Rounding = 1,
})

-- ตัวเม้าท์ (วาดเป็นลูกศรเม้าท์จริง ไม่ต้องใช้รูป)
local CursorGui = Instance.new("ScreenGui")
CursorGui.Name = "DragonCursor"
CursorGui.IgnoreGuiInset = true
CursorGui.ResetOnSpawn = false
CursorGui.DisplayOrder = 2147483647
CursorGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
if not pcall(function() CursorGui.Parent = (gethui and gethui()) or game:GetService("CoreGui") end) then
	CursorGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
end

local cursorImage
if CursorURL ~= "" then
	local getAsset = getcustomasset or getsynasset
	if CursorURL:find("rbxassetid") then
		cursorImage = CursorURL
	elseif getAsset and writefile then
		pcall(function()
			writefile("dragon_cursor.png", game:HttpGet(CursorURL))
			cursorImage = getAsset("dragon_cursor.png")
		end)
	end
end

local Cursor, Gradient
local FillRows = {} -- { frame, y }

if cursorImage then
	Cursor = Instance.new("ImageLabel")
	Cursor.Image = cursorImage
	Cursor.ScaleType = Enum.ScaleType.Fit
	Cursor.BackgroundTransparency = 1
	Gradient = Instance.new("UIGradient")
	Gradient.Parent = Cursor
else
	Cursor = Instance.new("Frame")
	Cursor.BackgroundTransparency = 1

	-- รูปทรงลูกศรเม้าท์ (พิกัด 0..1 ปลายลูกศรอยู่ที่ 0,0)
	local Poly = {
		{0.00, 0.00}, {0.00, 0.86}, {0.20, 0.68}, {0.34, 1.00},
		{0.48, 0.94}, {0.34, 0.62}, {0.60, 0.62},
	}
	local function Intervals(y)
		local xs = {}
		for i = 1, #Poly do
			local a, b = Poly[i], Poly[i % #Poly + 1]
			if (a[2] <= y and b[2] > y) or (b[2] <= y and a[2] > y) then
				table.insert(xs, a[1] + (y - a[2]) / (b[2] - a[2]) * (b[1] - a[1]))
			end
		end
		table.sort(xs)
		local out = {}
		for i = 1, #xs - 1, 2 do
			table.insert(out, { xs[i], xs[i + 1] })
		end
		return out
	end

	local N, T = 56, 0.045 -- จำนวนแถว, ความหนาขอบ
	local H = 1.7 / N

	-- ขอบสีดำ (วาดก่อน อยู่ด้านหลัง)
	for i = 0, N - 1 do
		local y = -T + (i + 0.5) / N * (1 + 2 * T)
		local list = {}
		for _, dy in ipairs({ -T, 0, T }) do
			for _, iv in ipairs(Intervals(y + dy)) do
				table.insert(list, { iv[1] - T, iv[2] + T })
			end
		end
		table.sort(list, function(a, b) return a[1] < b[1] end)
		local merged = {}
		for _, iv in ipairs(list) do
			local last = merged[#merged]
			if last and iv[1] <= last[2] then
				last[2] = math.max(last[2], iv[2])
			else
				table.insert(merged, { iv[1], iv[2] })
			end
		end
		for _, iv in ipairs(merged) do
			local f = Instance.new("Frame")
			f.BorderSizePixel = 0
			f.BackgroundColor3 = Color3.new(0, 0, 0)
			f.Position = UDim2.fromScale(iv[1], y - H / 2)
			f.Size = UDim2.fromScale(iv[2] - iv[1], H * (1 + 2 * T))
			f.ZIndex = 1
			f.Parent = Cursor
		end
	end

	-- ตัวลูกศร (เปลี่ยนสีทีละแถวเพื่อให้ไล่สีได้)
	for i = 0, N - 1 do
		local y = (i + 0.5) / N
		for _, iv in ipairs(Intervals(y)) do
			local f = Instance.new("Frame")
			f.BorderSizePixel = 0
			f.Position = UDim2.fromScale(iv[1], y - H / 2)
			f.Size = UDim2.fromScale(iv[2] - iv[1], H)
			f.ZIndex = 2
			f.Parent = Cursor
			table.insert(FillRows, { f, y })
		end
	end
end
Cursor.BorderSizePixel = 0
Cursor.Visible = false
Cursor.Parent = CursorGui

local hue, currentSize = 0, Options.CursorSize.Value
local function setSystemCursor(visible)
	pcall(function() UserInputService.MouseIconEnabled = visible end)
end

local cursorConn = RunService.RenderStepped:Connect(function(dt)
	local on = Toggles.CursorOn.Value
	Cursor.Visible = on
	setSystemCursor(not on)
	if not on then return end

	-- ขนาดเปลี่ยนแบบลื่น
	currentSize += (Options.CursorSize.Value - currentSize) * math.min(1, dt * 14)
	Cursor.Size = UDim2.fromOffset(currentSize, currentSize)

	local pos = UserInputService:GetMouseLocation()
	Cursor.Position = UDim2.fromOffset(pos.X, pos.Y)

	local rainbow = Toggles.CursorRainbow.Value
	if rainbow then
		hue = (hue + dt * 0.1 * Options.CursorRainbowSpeed.Value) % 1
	end
	local base = Options.CursorColor.Value

	if cursorImage then
		if rainbow then
			Gradient.Enabled = true
			Gradient.Color = ColorSequence.new({
				ColorSequenceKeypoint.new(0, Color3.fromHSV(hue, 1, 1)),
				ColorSequenceKeypoint.new(0.5, Color3.fromHSV((hue + 0.33) % 1, 1, 1)),
				ColorSequenceKeypoint.new(1, Color3.fromHSV((hue + 0.66) % 1, 1, 1)),
			})
			Gradient.Rotation = (Gradient.Rotation + dt * 90) % 360
			Cursor.ImageColor3 = Color3.new(1, 1, 1)
		else
			Gradient.Enabled = false
			Cursor.ImageColor3 = base
		end
	else
		for _, row in ipairs(FillRows) do
			if rainbow then
				row[1].BackgroundColor3 = Color3.fromHSV((hue + row[2] * 0.6) % 1, 0.9, 1)
			else
				local h, s, v = base:ToHSV()
				row[1].BackgroundColor3 = Color3.fromHSV(h, s, math.clamp(v * (1.1 - row[2] * 0.35), 0, 1))
			end
		end
	end
end)

Library:OnUnload(function()
	cursorConn:Disconnect()
	setSystemCursor(true)
	CursorGui:Destroy()
end)
-- ==========================================================================

-- ========================= ติ๊กถูกมุมขวาล่าง (ขึ้นเมื่อฟังก์ชันทำงานจริง) =========================
local StatusGui = Instance.new("ScreenGui")
StatusGui.Name = "DragonStatus"
StatusGui.IgnoreGuiInset = true
StatusGui.ResetOnSpawn = false
StatusGui.DisplayOrder = 2147483646
if not pcall(function() StatusGui.Parent = (gethui and gethui()) or game:GetService("CoreGui") end) then
	StatusGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
end

local StatusList = Instance.new("Frame")
StatusList.AnchorPoint = Vector2.new(1, 1)
StatusList.Position = UDim2.new(1, -10, 1, -10)
StatusList.Size = UDim2.fromOffset(130, 120)
StatusList.BackgroundTransparency = 1
StatusList.Parent = StatusGui
do
	local layout = Instance.new("UIListLayout")
	layout.FillDirection = Enum.FillDirection.Vertical
	layout.HorizontalAlignment = Enum.HorizontalAlignment.Right
	layout.VerticalAlignment = Enum.VerticalAlignment.Bottom
	layout.Padding = UDim.new(0, 3)
	layout.Parent = StatusList
end

local function Piece(parent, w, h, x, y, rot)
	local f = Instance.new("Frame")
	f.AnchorPoint = Vector2.new(0.5, 0.5)
	f.Size = UDim2.fromOffset(w, h)
	f.Position = UDim2.fromOffset(x, y)
	f.Rotation = rot
	f.BackgroundColor3 = Color3.new(1, 1, 1)
	f.BorderSizePixel = 0
	f.Parent = parent
	return f
end

local function MakeRow(name)
	local row = Instance.new("Frame")
	row.Size = UDim2.fromOffset(120, 20)
	row.BackgroundColor3 = Color3.fromRGB(14, 6, 24)
	row.BackgroundTransparency = 0.25
	row.BorderSizePixel = 0
	row.Visible = false
	row.Parent = StatusList
	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, 6)
	corner.Parent = row

	local label = Instance.new("TextLabel")
	label.BackgroundTransparency = 1
	label.Position = UDim2.fromOffset(6, 0)
	label.Size = UDim2.new(1, -32, 1, 0)
	label.Text = name
	label.TextColor3 = Color3.new(1, 1, 1)
	label.TextSize = 13
	label.Font = Enum.Font.GothamMedium
	label.TextXAlignment = Enum.TextXAlignment.Right
	label.Parent = row

	-- วงกลมเขียว + เครื่องหมายถูกที่วาดเอง
	local circle = Instance.new("Frame")
	circle.AnchorPoint = Vector2.new(1, 0.5)
	circle.Position = UDim2.new(1, -3, 0.5, 0)
	circle.Size = UDim2.fromOffset(16, 16)
	circle.BackgroundColor3 = Color3.fromRGB(60, 200, 110)
	circle.BorderSizePixel = 0
	circle.Parent = row
	local cc = Instance.new("UICorner")
	cc.CornerRadius = UDim.new(1, 0)
	cc.Parent = circle
	Piece(circle, 2, 5, 5.5, 9, -45)
	Piece(circle, 2, 9, 9.5, 7.5, 45)
	return row
end

local function CurrentParts()
	local char = LocalPlayer.Character
	return char and char:FindFirstChildOfClass("Humanoid"), char and char:FindFirstChild("HumanoidRootPart")
end

local StatusItems = {
	{ MakeRow("วิ่งเร็ว"), function()
		local hum = CurrentParts()
		if not (Toggles.FastRun.Value and hum and hum.Health > 0) then return false end
		return math.abs(hum.WalkSpeed - math.clamp(tonumber(Options.RunSpeed.Value) or 16, 1, 500)) < 0.5
	end },
	{ MakeRow("กระโดดไม่จำกัด"), function()
		local hum = CurrentParts()
		return Toggles.InfJump.Value and hum ~= nil and hum.Health > 0
	end },
	{ MakeRow("เดินทะลุ"), function()
		local hum, root = CurrentParts()
		return Toggles.Noclip.Value and hum ~= nil and root ~= nil and root.CanCollide == false
	end },
	{ MakeRow("บิน"), function()
		local hum, root = CurrentParts()
		return Toggles.Fly.Value and hum ~= nil and root ~= nil and flyBV ~= nil and flyBV.Parent == root
	end },
}

local statusConn = RunService.Heartbeat:Connect(function()
	for _, item in ipairs(StatusItems) do
		local ok, active = pcall(item[2])
		item[1].Visible = ok and active == true
	end
end)

Library:OnUnload(function()
	jumpRequestConn:Disconnect()
	noclipConn:Disconnect()
	flyConn:Disconnect()
	statusConn:Disconnect()
	StopFly()
	StatusGui:Destroy()
end)
-- ==========================================================================

-- ========================= หน้า "ออร่าผู้เล่น" (v2 วงเวทย์สมจริง) =========================
-- วงเวทย์วาดด้วย SurfaceGui + UIStroke = เส้นโค้งเนียนไม่เป็นเหลี่ยม มีแกนสว่าง+แสงฟุ้ง
-- หลายชั้นหมุนสวนทางกัน, คลื่นแสงแผ่ออก, ประกายลอยขึ้น, ลำแสง, ฮาโล, ลูกแสง, บลูม
local Lighting = game:GetService("Lighting")

local AuraBox = Tabs.Aura:AddLeftGroupbox("ออร่า", "sparkles")

AuraBox:AddToggle("AuraOn", { Text = "ออร่า", Default = false })
	:AddColorPicker("AuraColor", { Default = Color3.fromRGB(255, 255, 255), Title = "สีออร่า" })

AuraBox:AddToggle("AuraRainbow", { Text = "สีรุ้ง (ไล่สีอัตโนมัติ)", Default = false })

AuraBox:AddDropdown("AuraPattern", {
	Text = "ลายวงเวทย์",
	Values = { "ดาว 6 แฉก", "เพนตาแกรม 5 แฉก", "สี่เหลี่ยม" },
	Default = 1,
	Multi = false,
})

AuraBox:AddSlider("AuraSize", {
	Text = "ขนาดวงเวทย์",
	Default = 6, Min = 3, Max = 15, Rounding = 1, Suffix = " stud",
})

AuraBox:AddSlider("AuraSpin", {
	Text = "ความเร็วหมุน",
	Default = 3, Min = 0, Max = 10, Rounding = 1,
})

local AuraPartsBox = Tabs.Aura:AddRightGroupbox("ส่วนประกอบออร่า", "layers")
AuraPartsBox:AddToggle("AuraCircle", { Text = "วงเวทย์ใต้เท้า", Default = true })
AuraPartsBox:AddToggle("AuraRipple", { Text = "คลื่นแสงแผ่ออกจากวง", Default = true })
AuraPartsBox:AddToggle("AuraParticles", { Text = "ประกายลอยขึ้น", Default = true })
AuraPartsBox:AddToggle("AuraBeam", { Text = "ลำแสงขึ้นฟ้า", Default = false })
AuraPartsBox:AddToggle("AuraHalo", { Text = "ฮาโลบนหัว", Default = true })
AuraPartsBox:AddToggle("AuraOrbs", { Text = "ลูกแสงลอยรอบตัว", Default = true })
AuraPartsBox:AddSlider("AuraOrbCount", {
	Text = "จำนวนลูกแสง",
	Default = 3, Min = 1, Max = 8, Rounding = 0,
})
AuraPartsBox:AddToggle("AuraBloom", { Text = "แสงฟุ้ง (Bloom)", Default = true })
AuraPartsBox:AddLabel("ออร่าแสดงบนจอของคุณเท่านั้น (ฝั่ง client)", true)

local AURA_PATTERNS = {
	["ดาว 6 แฉก"] = { n = 6, k = 2, rot = -90 },
	["เพนตาแกรม 5 แฉก"] = { n = 5, k = 2, rot = -90 },
	["สี่เหลี่ยม"] = { n = 4, k = 1, rot = 45 },
}

local WHITE = Color3.new(1, 1, 1)
local MID = Vector2.new(0.5, 0.5)
local CANVAS, CENTER = 1024, 512

local AuraFolder
local Aura = {}
local auraTint = {} -- { instance, property, ผสมขาว 0..1, เป็น ColorSequence ไหม }
local auraNeedRebuild, auraLastChange = false, 0
local auraLastColor, auraLastTint = nil, 0
local auraHue, auraT, auraAge = 0, 0, 0
local auraBloom

local function Tint(inst, prop, white, isSeq)
	table.insert(auraTint, { inst, prop, white or 0, isSeq })
end

local function ApplyAuraColor(color)
	for _, t in ipairs(auraTint) do
		local c = color:Lerp(WHITE, t[3])
		t[1][t[2]] = t[4] and ColorSequence.new(c) or c
	end
end

local function Make(class, props, parent)
	local o = Instance.new(class)
	if o:IsA("GuiObject") then
		o.BorderSizePixel = 0
	end
	for k, v in pairs(props) do
		o[k] = v
	end
	o.Parent = parent
	return o
end

local function Pol(r, deg)
	local a = math.rad(deg)
	return CENTER + math.cos(a) * r, CENTER + math.sin(a) * r
end

local function Layer(parent)
	return Make("Frame", {
		AnchorPoint = MID,
		Position = UDim2.fromOffset(CENTER, CENTER),
		Size = UDim2.fromOffset(CANVAS, CANVAS),
		BackgroundTransparency = 1,
	}, parent)
end

-- วงกลมเนียน: แกนสว่าง + แสงฟุ้งโปร่งใสซ้อนข้างหลัง
local function GlowRing(parent, r, thick, glow, c)
	c = c or CENTER
	if glow then
		local g = Make("Frame", {
			AnchorPoint = MID, Position = UDim2.fromOffset(c, c),
			Size = UDim2.fromOffset(r * 2, r * 2), BackgroundTransparency = 1,
		}, parent)
		Make("UICorner", { CornerRadius = UDim.new(1, 0) }, g)
		Tint(Make("UIStroke", { Thickness = thick * 3.2, Transparency = 0.72 }, g), "Color", 0)
	end
	local f = Make("Frame", {
		AnchorPoint = MID, Position = UDim2.fromOffset(c, c),
		Size = UDim2.fromOffset(r * 2, r * 2), BackgroundTransparency = 1,
	}, parent)
	Make("UICorner", { CornerRadius = UDim.new(1, 0) }, f)
	Tint(Make("UIStroke", { Thickness = thick }, f), "Color", 0.55)
	return f
end

local function Seg(parent, x, y, len, thick, rot, white, trans)
	local f = Make("Frame", {
		AnchorPoint = MID, Position = UDim2.fromOffset(x, y),
		Size = UDim2.fromOffset(len, thick), Rotation = rot,
		BackgroundTransparency = trans or 0,
	}, parent)
	Tint(f, "BackgroundColor3", white)
	return f
end

local function Line(parent, x1, y1, x2, y2, thick, glow)
	local dx, dy = x2 - x1, y2 - y1
	local len = math.sqrt(dx * dx + dy * dy)
	local rot = math.deg(math.atan2(dy, dx))
	local mx, my = (x1 + x2) / 2, (y1 + y2) / 2
	if glow then
		Seg(parent, mx, my, len + thick * 2, thick * 3.2, rot, 0, 0.75)
	end
	Seg(parent, mx, my, len + thick * 0.6, thick, rot, 0.55)
end

-- ดาว {n/k} เช่น 6/2 = หกแฉก, 5/2 = เพนตาแกรม, 4/1 = สี่เหลี่ยม
local function Star(parent, r, n, k, rot, thick, glow)
	for i = 0, n - 1 do
		local x1, y1 = Pol(r, rot + i * 360 / n)
		local x2, y2 = Pol(r, rot + ((i + k) % n) * 360 / n)
		Line(parent, x1, y1, x2, y2, thick, glow)
	end
end

local function Dot(parent, x, y, d, white)
	local f = Make("Frame", {
		AnchorPoint = MID, Position = UDim2.fromOffset(x, y), Size = UDim2.fromOffset(d, d),
	}, parent)
	Make("UICorner", { CornerRadius = UDim.new(1, 0) }, f)
	Tint(f, "BackgroundColor3", white)
	return f
end

local function Diamond(parent, x, y, s)
	local f = Make("Frame", {
		AnchorPoint = MID, Position = UDim2.fromOffset(x, y), Size = UDim2.fromOffset(s, s),
		Rotation = 45, BackgroundTransparency = 1,
	}, parent)
	Tint(Make("UIStroke", { Thickness = 3 }, f), "Color", 0.5)
end

local function ClearAura()
	if AuraFolder then AuraFolder:Destroy() end
	AuraFolder = nil
	table.clear(auraTint)
	Aura = {}
	if auraBloom then
		auraBloom:Destroy()
		auraBloom = nil
	end
end

local function Sparkle(parent, rate, life, speed, size, spread)
	local e = Instance.new("ParticleEmitter")
	e.Texture = "rbxasset://textures/particles/sparkles_main.dds"
	e.Rate = rate
	e.Lifetime = life
	e.Speed = speed
	e.SpreadAngle = spread
	e.Size = NumberSequence.new({
		NumberSequenceKeypoint.new(0, size * 0.4),
		NumberSequenceKeypoint.new(0.3, size),
		NumberSequenceKeypoint.new(1, 0),
	})
	e.Transparency = NumberSequence.new({
		NumberSequenceKeypoint.new(0, 1),
		NumberSequenceKeypoint.new(0.15, 0.05),
		NumberSequenceKeypoint.new(0.75, 0.35),
		NumberSequenceKeypoint.new(1, 1),
	})
	e.LightEmission = 1
	e.LightInfluence = 0
	e.Rotation = NumberRange.new(0, 360)
	e.RotSpeed = NumberRange.new(-80, 80)
	e.Drag = 0.6
	e.Enabled = false
	e.Parent = parent
	Tint(e, "Color", 0.3, true)
	return e
end

local function BuildAura()
	ClearAura()
	AuraFolder = Instance.new("Folder")
	AuraFolder.Name = "DragonAura"
	AuraFolder.Parent = workspace

	local R = Options.AuraSize.Value
	local pat = AURA_PATTERNS[Options.AuraPattern.Value] or AURA_PATTERNS["ดาว 6 แฉก"]

	local function MakePart(size)
		local p = Instance.new("Part")
		p.Anchored = true
		p.CanCollide = false
		p.CanQuery = false
		p.CanTouch = false
		p.CastShadow = false
		p.Material = Enum.Material.SmoothPlastic
		p.Size = size
		p.Parent = AuraFolder
		return p
	end

	-- ===== วงเวทย์บนพื้น (SurfaceGui) =====
	local ground = MakePart(Vector3.new(R * 2, 0.05, R * 2))
	ground.Transparency = 1
	local sg = Make("SurfaceGui", {
		Face = Enum.NormalId.Top,
		SizingMode = Enum.SurfaceGuiSizingMode.FixedSize,
		CanvasSize = Vector2.new(CANVAS, CANVAS),
		LightInfluence = 0,
		Brightness = 2.5,
	}, ground)

	local root = Make("CanvasGroup", {
		AnchorPoint = MID, Position = UDim2.fromScale(0.5, 0.5), Size = UDim2.fromScale(1, 1),
		BackgroundTransparency = 1, GroupTransparency = 1,
	}, sg)
	local rootScale = Make("UIScale", { Scale = 0.25 }, root)

	-- ชั้น A (นอกสุด): วงหนา + วงบาง + ขีดบอกองศา
	local A = Layer(root)
	GlowRing(A, 478, 6, true)
	GlowRing(A, 440, 3, false)
	for i = 0, 59 do
		local a = i * 6
		local long = (i % 5 == 0)
		local len = long and 32 or 13
		local x, y = Pol(440 + len / 2, a)
		Seg(A, x, y, len, long and 5 or 3, a, 0.4)
	end

	-- ชั้น B: วงรอง + เส้นประ + ข้าวหลามตัด (หมุนทวนเข็ม)
	local B = Layer(root)
	GlowRing(B, 410, 3, false)
	for i = 0, 35 do
		local x, y = Pol(392, i * 10)
		Seg(B, x, y, 2 * math.pi * 392 / 36 * 0.6, 6, i * 10 + 90, 0.35)
	end
	for i = 0, 11 do
		local x, y = Pol(425, i * 30)
		Diamond(B, x, y, 18)
	end

	-- ชั้น C: ดาวหลัก + วงล้อมรอบ + จุดตามปลายแฉก
	local C = Layer(root)
	local rs = 372
	GlowRing(C, rs, 5, true)
	Star(C, rs, pat.n, pat.k, pat.rot, 6, true)
	if pat.n == 4 then
		Star(C, rs * 0.7, 4, 1, pat.rot + 45, 5, true)
	end
	local inner = rs * math.cos(math.pi * pat.k / pat.n) / math.cos(math.pi * (pat.k - 1) / pat.n)
	GlowRing(C, inner, 4, false)
	for i = 0, pat.n - 1 do
		local x, y = Pol(rs, pat.rot + i * 360 / pat.n)
		Dot(C, x, y, 24, 0.7)
	end

	-- ชั้น D (กลาง): วงเล็ก + จุด + เส้นประ (หมุนทวนเข็มเร็ว)
	local D = Layer(root)
	local rd = inner * 0.72
	GlowRing(D, rd, 4, true)
	for i = 0, 5 do
		local x, y = Pol(rd, pat.rot + i * 60)
		Dot(D, x, y, 16, 0.6)
	end
	for i = 0, 23 do
		local x, y = Pol(rd * 0.68, i * 15)
		Seg(D, x, y, 2 * math.pi * rd * 0.68 / 24 * 0.55, 4, i * 15 + 90, 0.4)
	end

	-- แกนกลาง (ไม่หมุน)
	GlowRing(root, 36, 5, true)
	Dot(root, CENTER, CENTER, 16, 0.8)

	-- คลื่นแสงแผ่ออก
	local ripples = {}
	for i = 1, 2 do
		local f = Make("Frame", {
			AnchorPoint = MID, Position = UDim2.fromOffset(CENTER, CENTER),
			Size = UDim2.fromOffset(60, 60), BackgroundTransparency = 1,
		}, root)
		Make("UICorner", { CornerRadius = UDim.new(1, 0) }, f)
		local st = Make("UIStroke", { Thickness = 6, Transparency = 1 }, f)
		Tint(st, "Color", 0.3)
		ripples[i] = { f, st }
	end

	-- แสงส่องพื้น
	local lightPart = MakePart(Vector3.new(0.2, 0.2, 0.2))
	lightPart.Transparency = 1
	local groundLight = Instance.new("PointLight")
	groundLight.Range = R * 1.7
	groundLight.Brightness = 2
	groundLight.Shadows = false
	groundLight.Parent = lightPart
	Tint(groundLight, "Color", 0)

	-- ประกายลอยขึ้นจากวง
	local holder = MakePart(Vector3.new(0.2, 0.2, 0.2))
	holder.Transparency = 1
	local emitters = {}
	local function AddEmitter(x, z, rate)
		local at = Instance.new("Attachment")
		at.Position = Vector3.new(x, 0, z)
		at.Parent = holder
		table.insert(emitters, Sparkle(at, rate, NumberRange.new(1.2, 2.4), NumberRange.new(2, 5), 0.45, Vector2.new(14, 14)))
	end
	for i = 0, 11 do
		local a = i / 12 * math.pi * 2
		AddEmitter(math.cos(a) * R * 0.85, math.sin(a) * R * 0.85, 3)
	end
	for i = 0, 5 do
		local a = i / 6 * math.pi * 2 + 0.26
		AddEmitter(math.cos(a) * R * 0.42, math.sin(a) * R * 0.42, 2)
	end

	-- ลำแสงขึ้นฟ้า
	local beam = MakePart(Vector3.new(18, R * 0.7, R * 0.7))
	beam.Shape = Enum.PartType.Cylinder
	beam.Material = Enum.Material.Neon
	beam.Transparency = 1
	Tint(beam, "Color", 0)
	local beamCore = MakePart(Vector3.new(18, R * 0.24, R * 0.24))
	beamCore.Shape = Enum.PartType.Cylinder
	beamCore.Material = Enum.Material.Neon
	beamCore.Transparency = 1
	Tint(beamCore, "Color", 0.6)

	-- ฮาโล (วงกลมเนียน มองเห็นทั้งบนและล่าง)
	local halo = MakePart(Vector3.new(2.5, 0.05, 2.5))
	halo.Transparency = 1
	local haloGuis = {}
	for _, face in ipairs({ Enum.NormalId.Top, Enum.NormalId.Bottom }) do
		local hg = Make("SurfaceGui", {
			Face = face, SizingMode = Enum.SurfaceGuiSizingMode.FixedSize,
			CanvasSize = Vector2.new(256, 256), LightInfluence = 0, Brightness = 3,
		}, halo)
		GlowRing(hg, 112, 8, true, 128)
		table.insert(haloGuis, hg)
	end
	local haloLight = Instance.new("PointLight")
	haloLight.Range = 7
	haloLight.Brightness = 1.2
	haloLight.Shadows = false
	haloLight.Parent = halo
	Tint(haloLight, "Color", 0)

	-- ลูกแสง + หางแสง + ประกาย
	local orbs = {}
	for i = 1, Options.AuraOrbCount.Value do
		local orb = MakePart(Vector3.new(0.5, 0.5, 0.5))
		orb.Shape = Enum.PartType.Ball
		orb.Material = Enum.Material.Neon
		Tint(orb, "Color", 0.35)
		local a0 = Instance.new("Attachment")
		a0.Position = Vector3.new(0, 0.2, 0)
		a0.Parent = orb
		local a1 = Instance.new("Attachment")
		a1.Position = Vector3.new(0, -0.2, 0)
		a1.Parent = orb
		local trail = Instance.new("Trail")
		trail.Attachment0 = a0
		trail.Attachment1 = a1
		trail.Lifetime = 0.7
		trail.LightEmission = 1
		trail.LightInfluence = 0
		trail.FaceCamera = true
		trail.WidthScale = NumberSequence.new(1, 0)
		trail.Transparency = NumberSequence.new(0.05, 1)
		trail.Parent = orb
		Tint(trail, "Color", 0.15, true)
		local light = Instance.new("PointLight")
		light.Range = 6
		light.Brightness = 1.6
		light.Shadows = false
		light.Parent = orb
		Tint(light, "Color", 0)
		local spark = Sparkle(orb, 8, NumberRange.new(0.4, 0.9), NumberRange.new(0.5, 1.5), 0.3, Vector2.new(180, 180))
		table.insert(orbs, { part = orb, trail = trail, light = light, spark = spark })
	end

	Aura = {
		ground = ground, sg = sg, root = root, rootScale = rootScale,
		A = A, B = B, C = C, D = D, ripples = ripples,
		lightPart = lightPart, groundLight = groundLight,
		holder = holder, emitters = emitters,
		beam = beam, beamCore = beamCore,
		halo = halo, haloGuis = haloGuis, haloLight = haloLight,
		orbs = orbs,
	}
	auraLastColor = nil
	auraNeedRebuild = false
end

for _, id in ipairs({ "AuraSize", "AuraPattern", "AuraOrbCount" }) do
	Options[id]:OnChanged(function()
		auraNeedRebuild = true
		auraLastChange = os.clock()
	end)
end

local rayParams = RaycastParams.new()
rayParams.FilterType = Enum.RaycastFilterType.Exclude

local auraConn = RunService.RenderStepped:Connect(function(dt)
	local char = LocalPlayer.Character
	local root = char and char:FindFirstChild("HumanoidRootPart")
	local head = char and char:FindFirstChild("Head")
	if not (Toggles.AuraOn.Value and root) then
		if AuraFolder then ClearAura() end
		return
	end

	if not (AuraFolder and AuraFolder.Parent) then
		BuildAura()
		auraAge = 0 -- เปิดใหม่: เล่นอนิเมชันเรียกวงเวทย์
	elseif auraNeedRebuild and os.clock() - auraLastChange > 0.25 then
		BuildAura() -- ปรับค่าสไลเดอร์: สร้างใหม่โดยไม่ต้องเล่นอินโทร
		auraAge = 10
	end
	auraT += dt
	auraAge += dt

	-- สี (โหมดรุ้งอัปเดตทุก ~0.05 วิ เพื่อไม่ให้หนักเครื่อง)
	local color
	if Toggles.AuraRainbow.Value then
		auraHue = (auraHue + dt * 0.15) % 1
		color = Color3.fromHSV(auraHue, 0.85, 1)
		if os.clock() - auraLastTint > 0.05 then
			auraLastTint = os.clock()
			auraLastColor = color
			ApplyAuraColor(color)
		end
	else
		color = Options.AuraColor.Value
		if color ~= auraLastColor then
			auraLastColor = color
			ApplyAuraColor(color)
		end
	end

	-- บลูม (ทำให้นีออนเรืองแสงฟุ้งสมจริง)
	if Toggles.AuraBloom.Value then
		if not (auraBloom and auraBloom.Parent) then
			pcall(function()
				auraBloom = Instance.new("BloomEffect")
				auraBloom.Name = "DragonAuraBloom"
				auraBloom.Intensity = 0.6
				auraBloom.Size = 26
				auraBloom.Threshold = 0.95
				auraBloom.Parent = Lighting
			end)
		end
	elseif auraBloom then
		auraBloom:Destroy()
		auraBloom = nil
	end

	-- หาพื้นใต้เท้า + ปรับวงให้แนบพื้นเอียง
	rayParams.FilterDescendantsInstances = { char, AuraFolder }
	local hit = workspace:Raycast(root.Position, Vector3.new(0, -12, 0), rayParams)
	local up = (hit and hit.Normal.Y > 0.6) and hit.Normal or Vector3.yAxis
	local gpos = hit and hit.Position or (root.Position - Vector3.new(0, 3, 0))
	local fwd = Vector3.zAxis - up * up.Z
	if fwd.Magnitude < 0.01 then fwd = Vector3.xAxis end
	local origin = gpos + up * 0.07
	local base = CFrame.lookAt(origin, origin + fwd.Unit, up)

	-- อนิเมชันเรียกวงเวทย์ (ขยาย + จางเข้า + หมุนเร็วแล้วช้าลง)
	local e = 1 - (1 - math.min(auraAge / 0.9, 1)) ^ 3
	Aura.rootScale.Scale = 0.25 + 0.75 * e
	Aura.root.GroupTransparency = 1 - e
	local intro = (1 - e) * 220
	local spin = math.deg(auraT * Options.AuraSpin.Value * 0.12)
	Aura.A.Rotation = spin + intro
	Aura.B.Rotation = -spin * 1.4 - intro
	Aura.C.Rotation = spin * 0.8 + intro * 0.6
	Aura.D.Rotation = -spin * 2.2

	-- แสงเต้นเป็นจังหวะเหมือนหายใจ
	local breathe = math.sin(auraT * 2.2)
	Aura.sg.Brightness = 2.4 + breathe * 0.5
	Aura.groundLight.Brightness = 2 + breathe * 0.6

	local showCircle = Toggles.AuraCircle.Value
	if Aura.root.Visible ~= showCircle then
		Aura.root.Visible = showCircle
		Aura.groundLight.Enabled = showCircle
	end

	-- คลื่นแสงแผ่ออก
	local showRipple = showCircle and Toggles.AuraRipple.Value
	for i, rp in ipairs(Aura.ripples) do
		if showRipple then
			local ph = (auraT / 3 + (i - 1) / 2) % 1
			local k = 1 - (1 - ph) ^ 2
			local d = 60 + 880 * k
			rp[1].Size = UDim2.fromOffset(d, d)
			rp[2].Thickness = 1 + 8 * (1 - ph)
			rp[2].Transparency = 0.1 + 0.9 * ph
		else
			rp[2].Transparency = 1
		end
	end

	-- ประกายลอยขึ้น
	local wantSparks = Toggles.AuraParticles.Value and auraAge > 0.4
	if Aura.sparksOn ~= wantSparks then
		Aura.sparksOn = wantSparks
		for _, em in ipairs(Aura.emitters) do em.Enabled = wantSparks end
	end

	-- ลำแสง
	if Toggles.AuraBeam.Value then
		Aura.beam.Transparency = 1 - (1 - (0.88 + 0.04 * breathe)) * e
		Aura.beamCore.Transparency = 1 - (1 - (0.72 + 0.06 * breathe)) * e
	else
		Aura.beam.Transparency = 1
		Aura.beamCore.Transparency = 1
	end

	local parts, cframes = {}, {}
	local function Add(part, cf)
		table.insert(parts, part)
		table.insert(cframes, cf)
	end
	Add(Aura.ground, base)
	Add(Aura.holder, base)
	Add(Aura.lightPart, CFrame.new(gpos + up * 1.2))
	local beamCF = base * CFrame.new(0, 9, 0) * CFrame.Angles(0, 0, math.pi / 2)
	Add(Aura.beam, beamCF)
	Add(Aura.beamCore, beamCF)

	-- ฮาโล (ลอยเอียงเบา ๆ)
	local showHalo = Toggles.AuraHalo.Value and head ~= nil
	if Aura.haloOn ~= showHalo then
		Aura.haloOn = showHalo
		for _, hg in ipairs(Aura.haloGuis) do hg.Enabled = showHalo end
		Aura.haloLight.Enabled = showHalo
	end
	if head then
		local haloPos = head.Position + Vector3.new(0, head.Size.Y / 2 + 0.7 + math.sin(auraT * 2) * 0.08, 0)
		Add(Aura.halo, CFrame.new(haloPos)
			* CFrame.Angles(math.rad(7) * math.sin(auraT * 1.4), 0, math.rad(7) * math.cos(auraT * 1.1)))
	end

	-- ลูกแสง
	local showOrbs = Toggles.AuraOrbs.Value
	local n = #Aura.orbs
	for i, o in ipairs(Aura.orbs) do
		if Aura.orbsOn ~= showOrbs then
			o.part.Transparency = showOrbs and 0 or 1
			o.trail.Enabled = showOrbs
			o.light.Enabled = showOrbs
			o.spark.Enabled = showOrbs
		end
		local a = auraT * (1.2 + Options.AuraSpin.Value * 0.15) + (i - 1) / n * math.pi * 2
		local rad = 2.3 + math.sin(auraT * 1.3 + i) * 0.3
		local y = root.Position.Y + 0.6 + math.sin(auraT * 2 + i * 1.7) * 1.1
		Add(o.part, CFrame.new(root.Position.X + math.cos(a) * rad, y, root.Position.Z + math.sin(a) * rad))
	end
	Aura.orbsOn = showOrbs

	if not pcall(function()
		workspace:BulkMoveTo(parts, cframes, Enum.BulkMoveMode.FireCFrameChanged)
	end) then
		for i, p in ipairs(parts) do p.CFrame = cframes[i] end
	end
end)

Library:OnUnload(function()
	auraConn:Disconnect()
	ClearAura()
end)
-- ==========================================================================

-- แปลปุ่มของ Obsidian เป็นภาษาไทย (Toggle / Lock)
local Thai = {
	["Toggle"] = "สลับ",
	["Lock"] = "ล็อก",
	["Unlock"] = "ปลดล็อก",
}

local function Localize(obj)
	if not (obj:IsA("TextButton") or obj:IsA("TextLabel")) then return end
	local function Apply()
		local t = Thai[obj.Text]
		if t then obj.Text = t end
	end
	Apply()
	obj:GetPropertyChangedSignal("Text"):Connect(Apply)
end

task.spawn(function()
	task.wait(1)
	local root = Library.ScreenGui
		or (gethui and gethui())
		or game:GetService("CoreGui")
	for _, v in ipairs(root:GetDescendants()) do
		Localize(v)
	end
	root.DescendantAdded:Connect(Localize)
end)
