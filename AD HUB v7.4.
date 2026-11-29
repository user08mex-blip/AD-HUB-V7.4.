local P=game:GetService("Players")
local LP,RS,UIS=P.LocalPlayer,game:GetService("RunService"),game:GetService("UserInputService")
local pg=LP.PlayerGui
if pg:FindFirstChild("MH")then pg.MH:Destroy()end
local HB,ESP,FLY,FC,Sz,HL,SP,SPB=false,false,false,false,4,{},nil,false
local SPD_ON2=false
local SPD_VAL=16
local NOCLIP=false
local INFJUMP=false
local G=Instance.new("ScreenGui",pg)G.Name,G.ResetOnSpawn,G.IgnoreGuiInset="MH",false,true
G.DisplayOrder=999
local TweenService=game:GetService("TweenService")
local function mk(c,p,par,r)local o=Instance.new(c)for k,v in pairs(p)do o[k]=v end o.Parent=par if r then Instance.new("UICorner",o).CornerRadius=r end return o end
local function stroke(o,color,th,trans)local s=Instance.new("UIStroke",o)s.Color,s.Thickness,s.ApplyStrokeMode=color,th or 1.5,Enum.ApplyStrokeMode.Border s.Transparency=trans or 0 return s end

-- ============================================================
-- 🏔️ PALETA — TEMÁTICA MONTE
-- ============================================================
local BLACK=Color3.fromRGB(18,14,10)
local BLACK_CARD=Color3.fromRGB(32,26,20)
local BLACK_SOFT=Color3.fromRGB(45,36,28)
local GREEN_NEON=Color3.fromRGB(110,170,80)
local GREEN_DARK=Color3.fromRGB(60,100,50)
local RED_NEON=Color3.fromRGB(195,90,55)
local RED_DARK=Color3.fromRGB(130,55,35)
local WHITE=Color3.fromRGB(235,225,205)
local GRAY=Color3.fromRGB(150,135,115)
local GOLD=Color3.fromRGB(215,170,80)

local IS_MOBILE = UIS.TouchEnabled and not UIS.MouseEnabled

-- ============================================================
-- 🎯 AIMBOT — VARIABLES GLOBALES
-- ============================================================
local AIM = false
local AIM_SMOOTH = 0.25
local AIM_FOV = 90
local AIM_WALLCHECK = true
local AIM_TARGET = nil
local AIM_TEAM = true
local AIM_DEBUG = false
local AIM_BIND_NAME = "AdHubAimbotLock"

-- ============================================================
-- 🧠 DETECCIÓN DE EQUIPO
-- ============================================================
local function esEnemigo(pl)
	if not pl or pl == LP then return false end
	local myTeam = LP.Team
	if myTeam == nil then return true end
	local suTeam = pl.Team
	if suTeam == nil then return true end
	return suTeam ~= myTeam
end

-- ============================================================
-- 🏔️ PANTALLA DE CARGA
-- ============================================================
local LOAD=mk("Frame",{Size=UDim2.new(1,0,1,0),BackgroundColor3=BLACK,BorderSizePixel=0,ZIndex=200},G)

local GRID=mk("Frame",{Size=UDim2.new(1,0,1,0),BackgroundColor3=Color3.fromRGB(10,8,5),BorderSizePixel=0,ZIndex=200},LOAD)
local gridGrad=Instance.new("UIGradient",GRID)
gridGrad.Color=ColorSequence.new{ColorSequenceKeypoint.new(0,Color3.fromRGB(30,25,15)),ColorSequenceKeypoint.new(0.5,Color3.fromRGB(12,10,6)),ColorSequenceKeypoint.new(1,Color3.fromRGB(30,25,15))}
gridGrad.Rotation=90

local particles = {}
for i=1,60 do
	local p=mk("Frame",{Size=UDim2.new(0,math.random(1,3),0,math.random(4,10)),Position=UDim2.new(math.random(),0,math.random(),0),BackgroundColor3=GREEN_NEON,BorderSizePixel=0,ZIndex=201},LOAD,UDim.new(1,0))
	p.BackgroundTransparency=math.random(40,90)/100
	table.insert(particles,{obj=p,speed=math.random(10,40)/1000})
end
task.spawn(function()
	while LOAD.Parent do
		for _,pt in ipairs(particles) do
			if pt.obj.Parent then
				local pos=pt.obj.Position
				local newY=pos.Y.Scale + pt.speed
				if newY > 1 then pt.obj.Position=UDim2.new(math.random(),0,0,0)
				else pt.obj.Position=UDim2.new(pos.X.Scale,0,newY,0) end
			end
		end
		task.wait(0.03)
	end
end)

local LCW, LCH = IS_MOBILE and 300 or 420, IS_MOBILE and 340 or 340
local LC=mk("Frame",{Size=UDim2.new(0,LCW,0,LCH),Position=UDim2.new(0.5,-LCW/2,0.5,-LCH/2),BackgroundColor3=BLACK_CARD,BorderSizePixel=0,ZIndex=205},LOAD,UDim.new(0,20))
stroke(LC,GREEN_NEON,2.5)

for i=1,4 do
	local leaves = {"🌲","🍃","🌲","🍃"}
	local cornerPositions = {UDim2.new(0,-12,0,-12),UDim2.new(1,-12,0,-12),UDim2.new(0,-12,1,-12),UDim2.new(1,-12,1,-12)}
	mk("TextLabel",{Size=UDim2.new(0,24,0,24),Position=cornerPositions[i],BackgroundTransparency=1,Text=leaves[i],TextSize=18,ZIndex=215},LC)
end

local LOGO=mk("TextLabel",{Size=UDim2.new(0,110,0,110),Position=UDim2.new(0.5,-55,0,25),BackgroundColor3=BLACK_SOFT,Text="🌲",TextSize=64,Font=Enum.Font.GothamBlack,BorderSizePixel=0,ZIndex=212},LC,UDim.new(1,0))
local logoStroke=stroke(LOGO,GREEN_NEON,3)
task.spawn(function()
	while LOGO.Parent do
		local t=(math.sin(tick()*4)+1)/2
		logoStroke.Color=GREEN_NEON:Lerp(RED_NEON,t*0.6)
		logoStroke.Transparency=1-t*0.5
		task.wait(0.03)
	end
end)

local LT=mk("TextLabel",{Size=UDim2.new(1,0,0,38),Position=UDim2.new(0,0,0,145),BackgroundTransparency=1,Text="[ AD HUB V.7.5 ]",TextColor3=GREEN_NEON,TextSize=IS_MOBILE and 22 or 26,Font=Enum.Font.Code,ZIndex=211},LC)
stroke(LT,GREEN_DARK,2)
task.spawn(function()
	while LT.Parent do
		local t=(math.sin(tick()*3)+1)/2
		LT.TextColor3=GREEN_NEON:Lerp(WHITE,t*0.3)
		task.wait(0.05)
	end
end)

mk("TextLabel",{Size=UDim2.new(1,0,0,18),Position=UDim2.new(0,0,0,185),BackgroundTransparency=1,Text=">>> SISTEMA HACKER V.7.5 <<<",TextColor3=RED_NEON,TextSize=IS_MOBILE and 10 or 11,Font=Enum.Font.Code,ZIndex=211},LC)
mk("TextLabel",{Size=UDim2.new(0.9,0,0,36),Position=UDim2.new(0.05,0,0,210),BackgroundTransparency=1,Text="Hola gracias por usar AD HUB V.7.5 🌲\n¡Diviértete! 😜",TextColor3=WHITE,TextSize=IS_MOBILE and 11 or 12,Font=Enum.Font.Code,TextWrapped=true,ZIndex=211},LC)

local LBarBG=mk("Frame",{Size=UDim2.new(0.85,0,0,12),Position=UDim2.new(0.075,0,1,-68),BackgroundColor3=BLACK_SOFT,BorderSizePixel=0,ZIndex=211},LC,UDim.new(1,0))
stroke(LBarBG,GREEN_DARK,1.5)
local LBar=mk("Frame",{Size=UDim2.new(0,0,1,-2),Position=UDim2.new(0,1,0,1),BackgroundColor3=GREEN_NEON,BorderSizePixel=0,ZIndex=212},LBarBG,UDim.new(1,0))
local LBarG=Instance.new("UIGradient",LBar)
LBarG.Color=ColorSequence.new{ColorSequenceKeypoint.new(0,GREEN_NEON),ColorSequenceKeypoint.new(0.5,WHITE),ColorSequenceKeypoint.new(1,RED_NEON)}
LBarG.Offset=Vector2.new(-1,0)
task.spawn(function()
	while LOAD.Parent do
		LBarG.Offset=Vector2.new(LBarG.Offset.X+0.02,0)
		if LBarG.Offset.X>1 then LBarG.Offset=Vector2.new(-1,0) end
		task.wait(0.03)
	end
end)

local LPct=mk("TextLabel",{Size=UDim2.new(0.2,0,0,16),Position=UDim2.new(0.4,0,1,-48),BackgroundTransparency=1,Text="0%",TextColor3=GREEN_NEON,TextSize=14,Font=Enum.Font.Code,ZIndex=211},LC)
local LLog=mk("TextLabel",{Size=UDim2.new(0.85,0,0,16),Position=UDim2.new(0.075,0,1,-28),BackgroundTransparency=1,Text="",TextColor3=GREEN_NEON,TextSize=IS_MOBILE and 9 or 10,Font=Enum.Font.Code,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=211},LC)
local LCursor=mk("Frame",{Size=UDim2.new(0,6,0,12),Position=UDim2.new(0.075,0,1,-28),BackgroundColor3=GREEN_NEON,BorderSizePixel=0,ZIndex=211},LC)
task.spawn(function()
	while LOAD.Parent do
		LCursor.Visible=not LCursor.Visible
		task.wait(0.4)
	end
end)

local loadMsgs={"> [SYS] Iniciando conexion segura...","> [SYS] Autenticando firma del cliente...","> [SYS] Descifrando paquetes de red...","> [SYS] Inyectando kernel hack...","> [SYS] Verificando integridad...","> [SYS] Cargando Hitbox Engine...","> [SYS] Cargando ESP Visualizer...","> [SYS] Cargando Fly Controller...","> [SYS] Cargando Speed Gatito...","> [SYS] Cargando Noclip Module...","> [SYS] Cargando Infinite Jump...","> [SYS] Cargando Aimbot Engine...","> [SYS] Bypass anticheat... [OK]","> [SYS] ¡ACCESO CONCEDIDO! 🌲"}

local function typewriter(label, text, speed, cursor)
	local i=0
	local conn
	conn=RS.RenderStepped:Connect(function()
		if not label.Parent then conn:Disconnect() return end
		i=i+1
		label.Text=string.sub(text,1,i)
		if cursor then cursor.Position=UDim2.new(label.AbsolutePosition.X+label.TextBounds.X,0,cursor.Position.Y.Scale,cursor.Position.Y.Offset) end
		if i>=#text then conn:Disconnect() end
	end)
	task.wait(#text*speed)
end

task.spawn(function()
	for i=1,#loadMsgs do
		LLog.Text=""
		typewriter(LLog,loadMsgs[i],0.015,LCursor)
		local pct=math.floor((i/#loadMsgs)*100)
		LPct.Text=pct.."%"
		LBar:TweenSize(UDim2.new(i/#loadMsgs,0,1,-2),Enum.EasingDirection.Out,Enum.EasingStyle.Quad,0.25,true)
		task.wait(0.4)
	end
	task.wait(0.5)
	TweenService:Create(LOAD,TweenInfo.new(0.5,Enum.EasingStyle.Quad,Enum.EasingDirection.In),{BackgroundTransparency=1}):Play()
	for _,child in ipairs(LC:GetDescendants()) do
		if child:IsA("TextLabel") or child:IsA("Frame") or child:IsA("TextButton") then
			pcall(function() child.BackgroundTransparency=1 end)
			pcall(function() child.TextTransparency=1 end)
		end
	end
	task.wait(0.55)
	LOAD:Destroy()
end)

-- ============================================================
-- 🏔️ GUI PRINCIPAL
-- ============================================================
local PW, PH = IS_MOBILE and 340 or 340, IS_MOBILE and 500 or 500
local M=mk("Frame",{Size=UDim2.new(0,PW,0,PH),Position=UDim2.new(0.5,-PW/2,0.5,-PH/2),BackgroundColor3=BLACK,BorderSizePixel=0,Active=true,Draggable=true},G,UDim.new(0,20))
M.AnchorPoint=Vector2.new(0.5,0.5)
stroke(M,GREEN_NEON,2.5)

local MG=Instance.new("UIGradient",M)
MG.Color=ColorSequence.new{ColorSequenceKeypoint.new(0,BLACK),ColorSequenceKeypoint.new(0.5,BLACK_CARD),ColorSequenceKeypoint.new(1,BLACK)}
MG.Rotation=45

local NEON_TOP=mk("Frame",{Size=UDim2.new(1,-20,0,2),Position=UDim2.new(0,10,0,8),BackgroundColor3=GREEN_NEON,BorderSizePixel=0},M,UDim.new(1,0))
local neonTopGrad=Instance.new("UIGradient",NEON_TOP)
neonTopGrad.Color=ColorSequence.new{ColorSequenceKeypoint.new(0,GREEN_NEON),ColorSequenceKeypoint.new(0.5,WHITE),ColorSequenceKeypoint.new(1,RED_NEON)}

local HEADER=mk("Frame",{Size=UDim2.new(1,0,0,70),Position=UDim2.new(0,0,0,16),BackgroundTransparency=1,BorderSizePixel=0},M)
mk("TextLabel",{Size=UDim2.new(0,40,0,50),Position=UDim2.new(0,8,0,10),BackgroundTransparency=1,Text="🏔️",TextSize=32,Font=Enum.Font.GothamBlack},HEADER)
local ICON=mk("Frame",{Size=UDim2.new(0,48,0,48),Position=UDim2.new(0,52,0,11),BackgroundColor3=BLACK_SOFT,BorderSizePixel=0},HEADER,UDim.new(1,0))
stroke(ICON,GREEN_NEON,2)
mk("TextLabel",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,Text="🌲",TextSize=28,Font=Enum.Font.GothamBlack},ICON)
local T=mk("TextLabel",{Size=UDim2.new(1,-160,0,26),Position=UDim2.new(0,106,0,10),BackgroundTransparency=1,Text="AD HUB V.7.5",TextColor3=GREEN_NEON,TextSize=18,Font=Enum.Font.Code,TextXAlignment=Enum.TextXAlignment.Left},HEADER)
mk("TextLabel",{Size=UDim2.new(1,-160,0,14),Position=UDim2.new(0,106,0,38),BackgroundTransparency=1,Text="// SISTEMA HACKER V.7.5",TextColor3=RED_NEON,TextSize=10,Font=Enum.Font.Code,TextXAlignment=Enum.TextXAlignment.Left},HEADER)
mk("TextLabel",{Size=UDim2.new(0,40,0,50),Position=UDim2.new(1,-48,0,10),BackgroundTransparency=1,Text="🏔️",TextSize=32,Font=Enum.Font.GothamBlack},HEADER)

local MINB=mk("TextButton",{Size=UDim2.new(0,26,0,26),Position=UDim2.new(1,-62,0,10),BackgroundColor3=BLACK_SOFT,BorderSizePixel=0,Text="−",TextColor3=GREEN_NEON,TextSize=18,Font=Enum.Font.GothamBlack,AutoButtonColor=false},HEADER,UDim.new(0,6))
stroke(MINB,GREEN_NEON,1.5)
local XB_H=mk("TextButton",{Size=UDim2.new(0,26,0,26),Position=UDim2.new(1,-32,0,10),BackgroundColor3=BLACK_SOFT,BorderSizePixel=0,Text="✖",TextColor3=RED_NEON,TextSize=12,Font=Enum.Font.GothamBlack,AutoButtonColor=false},HEADER,UDim.new(0,6))
stroke(XB_H,RED_NEON,1.5)

local SEP=mk("Frame",{Size=UDim2.new(1,-24,0,1),Position=UDim2.new(0,12,0,96),BackgroundColor3=GREEN_DARK,BorderSizePixel=0},M)
local TABBAR=mk("Frame",{Size=UDim2.new(1,-24,0,40),Position=UDim2.new(0,12,0,106),BackgroundColor3=BLACK_SOFT,BorderSizePixel=0},M,UDim.new(0,10))
stroke(TABBAR,GREEN_DARK,1)

local tabNames = {"🌲 COMBATE","🍃 MOVIL","🌲 TP","⚙️ CONFIG"}
local tabs = {}
local contentFrames = {}
for i, name in ipairs(tabNames) do
	local tab = mk("TextButton",{Size=UDim2.new(0.25,-3,1,-6),Position=UDim2.new((i-1)*0.25,2,0,3),BackgroundColor3=i==1 and GREEN_DARK or BLACK_SOFT,BorderSizePixel=0,Text=name,TextColor3=i==1 and GREEN_NEON or GRAY,TextSize=9,Font=Enum.Font.Code,AutoButtonColor=false},TABBAR,UDim.new(0,6))
	stroke(tab,i==1 and GREEN_NEON or GREEN_DARK,1)
	table.insert(tabs,tab)
end

local CONTENT=mk("Frame",{Size=UDim2.new(1,-24,1,-156),Position=UDim2.new(0,12,0,150),BackgroundTransparency=1,BorderSizePixel=0},M)
for i = 1, 4 do
	contentFrames[i] = mk("Frame",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,BorderSizePixel=0,Visible=(i==1)},CONTENT)
end

for i, tab in ipairs(tabs) do
	tab.MouseButton1Click:Connect(function()
		for j, t in ipairs(tabs) do
			t.TextColor3 = j==i and GREEN_NEON or GRAY
			t.BackgroundColor3 = j==i and GREEN_DARK or BLACK_SOFT
			contentFrames[j].Visible = (j==i)
		end
	end)
end

-- ============================================================
-- 🎴 TARJETAS
-- ============================================================
local CARD_H = 64
local function crearCard(parent, y, icon, titulo, subtitulo, colorAccent)
	local card = mk("Frame",{Size=UDim2.new(1,0,0,CARD_H),Position=UDim2.new(0,0,0,y),BackgroundColor3=BLACK_CARD,BorderSizePixel=0},parent,UDim.new(0,10))
	stroke(card,colorAccent or GREEN_DARK,1.5)
	mk("Frame",{Size=UDim2.new(1,-12,0,2),Position=UDim2.new(0,6,0,4),BackgroundColor3=colorAccent or GREEN_NEON,BorderSizePixel=0},card,UDim.new(1,0))
	local ic = mk("Frame",{Size=UDim2.new(0,CARD_H-18,0,CARD_H-18),Position=UDim2.new(0,10,0,9),BackgroundColor3=BLACK_SOFT,BorderSizePixel=0},card,UDim.new(1,0))
	stroke(ic,colorAccent or GREEN_NEON,1.5)
	mk("TextLabel",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,Text=icon,TextSize=22,Font=Enum.Font.GothamBlack},ic)
	mk("TextLabel",{Size=UDim2.new(1,-120,0,20),Position=UDim2.new(0,60,0,12),BackgroundTransparency=1,Text=titulo,TextColor3=WHITE,TextSize=13,Font=Enum.Font.Code,TextXAlignment=Enum.TextXAlignment.Left},card)
	mk("TextLabel",{Size=UDim2.new(1,-120,0,14),Position=UDim2.new(0,60,0,32),BackgroundTransparency=1,Text=subtitulo,TextColor3=GRAY,TextSize=10,Font=Enum.Font.Code,TextXAlignment=Enum.TextXAlignment.Left},card)
	local btn = mk("TextButton",{Size=UDim2.new(0,70,0,38),Position=UDim2.new(1,-80,0.5,-19),BackgroundColor3=BLACK_SOFT,BorderSizePixel=0,Text="OFF",TextColor3=GRAY,TextSize=11,Font=Enum.Font.Code,AutoButtonColor=false},card,UDim.new(0,8))
	stroke(btn,colorAccent or GREEN_DARK,1.5)
	return card, btn
end

local tab1 = contentFrames[1]
local cardHB, btnHB = crearCard(tab1, 0, "🌲", "HITBOX", "Solo enemigos", RED_NEON)
local cardESP, btnESP = crearCard(tab1, CARD_H+8, "👁️", "ESP", "Solo enemigos", GREEN_NEON)

local cardAIM, btnAIM = crearCard(tab1, (CARD_H+8)*2, "🎯", "AIMBOT", "Apunta al enemigo", RED_NEON)
local cardAIMCFG = mk("TextButton",{Size=UDim2.new(1,0,0,32),Position=UDim2.new(0,0,0,(CARD_H+8)*2+CARD_H+6),BackgroundColor3=BLACK_SOFT,BorderSizePixel=0,Text="⚙️ CONFIGURAR AIMBOT",TextColor3=GOLD,TextSize=11,Font=Enum.Font.Code,AutoButtonColor=false},tab1,UDim.new(0,8))
stroke(cardAIMCFG,GOLD,1.5)

local SL = mk("TextLabel",{Size=UDim2.new(1,0,0,20),Position=UDim2.new(0,0,0,(CARD_H+8)*3+50),BackgroundTransparency=1,Text="🌲 TAMAÑO DEL HITBOX: 4",TextColor3=GREEN_NEON,TextSize=11,Font=Enum.Font.Code,TextXAlignment=Enum.TextXAlignment.Left},tab1)
local SB = mk("Frame",{Size=UDim2.new(1,0,0,8),Position=UDim2.new(0,0,0,(CARD_H+8)*3+78),BackgroundColor3=BLACK_SOFT,BorderSizePixel=0},tab1,UDim.new(1,0))
stroke(SB,GREEN_DARK,1.5)
local SF = mk("Frame",{Size=UDim2.new(0.35,0,1,0),BackgroundColor3=GREEN_NEON,BorderSizePixel=0},SB,UDim.new(1,0))
local KNOB=mk("Frame",{Size=UDim2.new(0,20,0,20),Position=UDim2.new(0.35,-10,0.5,-10),BackgroundColor3=GREEN_NEON,BorderSizePixel=0},SB,UDim.new(1,0))
stroke(KNOB,WHITE,2)
local ST = mk("TextButton",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1},SB)

-- 🐛 FIX #1: cards más juntas (CARD_H+4) para que la 5ta quepa
local tab2 = contentFrames[2]
local cardFLY, btnFLY = crearCard(tab2, 0, "✈️", "FLY", "Vuela por el mapa", GREEN_NEON)
local cardFC, btnFC = crearCard(tab2, (CARD_H+4), "🚗", "FLY CAR", "Vuela tu vehículo", GREEN_NEON)
local cardSPD, btnSPD = crearCard(tab2, (CARD_H+4)*2, "🐱", "SPEED GATITO", "Ajusta velocidad", GOLD)
local cardNOCLIP, btnNOCLIP = crearCard(tab2, (CARD_H+4)*3, "👻", "NOCLIP", "Atraviesa paredes", GREEN_NEON)
local cardINF, btnINF = crearCard(tab2, (CARD_H+4)*4, "💨", "INFINITE JUMP", "Salta en el aire", GREEN_NEON)

-- ============================================================
-- 🏔️ TAB 3: TELEPORT
-- ============================================================
local tab3 = contentFrames[3]
mk("TextLabel",{Size=UDim2.new(1,0,0,20),BackgroundTransparency=1,Text="🌲 Toca un jugador para teleportarte",TextColor3=GREEN_NEON,TextSize=11,Font=Enum.Font.Code,TextXAlignment=Enum.TextXAlignment.Left},tab3)
local RB = mk("TextButton",{Size=UDim2.new(0,150,0,32),Position=UDim2.new(0,0,0,26),BackgroundColor3=GREEN_DARK,BorderSizePixel=0,Text="🔄 REFRESCAR",TextColor3=WHITE,TextSize=11,Font=Enum.Font.Code,AutoButtonColor=false},tab3,UDim.new(0,7))
stroke(RB,GREEN_NEON,1.5)
local Counter = mk("TextLabel",{Size=UDim2.new(0,100,0,30),Position=UDim2.new(1,-100,0,30),BackgroundTransparency=1,Text="Jugadores: 0",TextColor3=GRAY,TextSize=10,Font=Enum.Font.Code,TextXAlignment=Enum.TextXAlignment.Right},tab3)
local ScrollFrame = mk("ScrollingFrame",{Size=UDim2.new(1,0,1,-76),Position=UDim2.new(0,0,0,74),BackgroundColor3=BLACK_SOFT,BorderSizePixel=0,CanvasSize=UDim2.new(0,0,0,0),ScrollBarThickness=6,ScrollBarImageColor3=GREEN_NEON,ScrollingDirection=Enum.ScrollingDirection.Y},tab3,UDim.new(0,8))
stroke(ScrollFrame,GREEN_DARK,1)
local UIListLayout = Instance.new("UIListLayout",ScrollFrame)
UIListLayout.Padding = UDim.new(0,5)
UIListLayout.SortOrder = Enum.SortOrder.LayoutOrder
local UIPadding = Instance.new("UIPadding",ScrollFrame)
UIPadding.PaddingTop = UDim.new(0,6)
UIPadding.PaddingLeft = UDim.new(0,6)
UIPadding.PaddingRight = UDim.new(0,6)

local function desactivarCaida(hum)
	if not hum then return end
	pcall(function()
		hum:SetStateEnabled(Enum.HumanoidStateType.Freefall, false)
		hum:SetStateEnabled(Enum.HumanoidStateType.FallingDown, false)
		hum:SetStateEnabled(Enum.HumanoidStateType.Landed, false)
	end)
end
local function restaurarCaida(hum)
	if not hum then return end
	task.wait(1)
	pcall(function()
		hum:SetStateEnabled(Enum.HumanoidStateType.Freefall, true)
		hum:SetStateEnabled(Enum.HumanoidStateType.FallingDown, true)
		hum:SetStateEnabled(Enum.HumanoidStateType.Landed, true)
	end)
end

local function doJumpTo(myHRP, myHum, targetHRP)
	if not myHRP or not targetHRP then return end
	local offset = Vector3.new(3, 0, 3)
	local destino = targetHRP.CFrame + offset
	desactivarCaida(myHum)
	TweenService:Create(myHRP, TweenInfo.new(0.3, Enum.EasingStyle.Linear), {CFrame = destino}):Play()
	local startTime = tick()
	local conn
	conn = RS.Heartbeat:Connect(function()
		if tick() - startTime > 0.8 then conn:Disconnect() return end
		if myHRP and myHRP.Parent and targetHRP and targetHRP.Parent then
			myHRP.CFrame = targetHRP.CFrame + offset
			myHRP.Velocity = Vector3.zero
			myHRP.AssemblyLinearVelocity = Vector3.zero
		end
	end)
	if myHum then myHum:MoveTo(destino.Position) end
	-- 🐛 FIX #3: línea de Health client-side eliminada (no hacía nada)
	task.spawn(function() restaurarCaida(myHum) end)
end

local function teleportTo(target)
	if not target or target == LP then return end
	local myChar = LP.Character
	if not myChar then return end
	local myHRP = myChar:FindFirstChild("HumanoidRootPart")
	local myHum = myChar:FindFirstChildOfClass("Humanoid")
	if not myHRP then return end
	local targetChar = target.Character
	if targetChar then
		local targetHRP = targetChar:FindFirstChild("HumanoidRootPart")
		if targetHRP then doJumpTo(myHRP, myHum, targetHRP) return end
	end
	desactivarCaida(myHum)
	for i = 1, 30 do
		if not target.Character then break end
		local newTargetChar = target.Character
		if newTargetChar then
			local newTargetHRP = newTargetChar:FindFirstChild("HumanoidRootPart")
			if newTargetHRP then doJumpTo(myHRP, myHum, newTargetHRP) task.spawn(function() restaurarCaida(myHum) end) return end
		end
		task.wait(0.1)
	end
	task.spawn(function() restaurarCaida(myHum) end)
end

local function refreshList()
	for _, child in ipairs(ScrollFrame:GetChildren()) do
		if child:IsA("TextButton") then child:Destroy() end
	end
	local count = 0
	for _, pl in ipairs(P:GetPlayers()) do
		if pl ~= LP then
			count += 1
			local esEnem = esEnemigo(pl)
			local btn = mk("TextButton",{Size=UDim2.new(1,-12,0,40),BackgroundColor3=BLACK_CARD,BorderSizePixel=0,Text="  "..(esEnem and "🌲 " or "🛡️ ")..pl.Name,TextColor3=esEnem and GREEN_NEON or GOLD,TextSize=12,Font=Enum.Font.Code,TextXAlignment=Enum.TextXAlignment.Left,AutoButtonColor=true,LayoutOrder=count},ScrollFrame,UDim.new(0,8))
			stroke(btn,esEnem and GREEN_DARK or GOLD,1)
			btn.MouseButton1Click:Connect(function() teleportTo(pl) end)
		end
	end
	Counter.Text = "Jugadores: "..count
	ScrollFrame.CanvasSize = UDim2.new(0,0,0,count*45 + 12)
end
RB.MouseButton1Click:Connect(refreshList)
refreshList()
P.PlayerAdded:Connect(function() if ScrollFrame.Parent then task.wait(0.5) refreshList() end end)
P.PlayerRemoving:Connect(function() if ScrollFrame.Parent then task.wait(0.3) refreshList() end end)

-- ============================================================
-- 🏔️ TAB 4: CONFIG
-- ============================================================
local tab4 = contentFrames[4]
local cardSP, btnSP = crearCard(tab4, 0, "⛺", "SPAWN POINT", "Guarda tu posición", GOLD)
local INFO = mk("Frame",{Size=UDim2.new(1,0,0,130),Position=UDim2.new(0,0,0,CARD_H+10),BackgroundColor3=BLACK_SOFT,BorderSizePixel=0},tab4,UDim.new(0,10))
stroke(INFO,GREEN_DARK,1)
mk("TextLabel",{Size=UDim2.new(1,-16,1,-16),Position=UDim2.new(0,8,0,8),BackgroundTransparency=1,Text="[ INFO DEL SISTEMA ]\n\n• ESP solo detecta ENEMIGOS\n• Hitbox solo a ENEMIGOS\n• Aimbot solo a ENEMIGOS\n• Tecla E = Aim (mantener)\n• WASD / joystick para moverte\n• Space/Ctrl para Fly\n• Noclip: atraviesa paredes\n• Infinite Jump: salta en el aire\n\n[!] Fly + Speed NO funcionan juntos",TextColor3=GREEN_NEON,TextSize=9,Font=Enum.Font.Code,TextWrapped=true,TextYAlignment=Enum.TextYAlignment.Top,TextXAlignment=Enum.TextXAlignment.Left},INFO)
local CL=mk("TextButton",{Size=UDim2.new(1,0,0,40),Position=UDim2.new(0,0,1,-40),BackgroundColor3=RED_DARK,BorderSizePixel=0,Text="🌲 CERRAR AD HUB V.7.5 🌲",TextColor3=WHITE,TextSize=12,Font=Enum.Font.Code,AutoButtonColor=false},tab4,UDim.new(0,10))
stroke(CL,RED_NEON,2)

-- ============================================================
-- 🚀 LÓGICA: FLY
-- ============================================================
local LV, AO, CN
local JV = Vector2.zero
local JS=110*1.7 local KS=46*1.7 local JR=46*1.7
local J=mk("Frame",{Size=UDim2.new(0,JS,0,JS),Position=UDim2.new(0,20,1,-(JS+20)),BackgroundColor3=BLACK_CARD,BorderSizePixel=0,Visible=false,Active=true,ZIndex=60},G,UDim.new(1,0))
stroke(J,GREEN_NEON,2.5)
local K=mk("Frame",{Size=UDim2.new(0,KS,0,KS),Position=UDim2.new(0.5,-KS/2,0.5,-KS/2),BackgroundColor3=GREEN_DARK,BorderSizePixel=0,ZIndex=61},J,UDim.new(1,0))
stroke(K,GREEN_NEON,2.5)
local function ju(i)
	local c=J.AbsolutePosition+J.AbsoluteSize/2
	local d=Vector2.new(i.Position.X,i.Position.Y)-c
	if d.Magnitude>JR then d=d.Unit*JR end
	JV=d/JR
	K.Position=UDim2.new(0.5,-KS/2+d.X,0.5,-KS/2+d.Y)
end
J.InputBegan:Connect(function(i)if i.UserInputType==Enum.UserInputType.Touch or i.UserInputType==Enum.UserInputType.MouseButton1 then ju(i)end end)
J.InputEnded:Connect(function(i)if i.UserInputType==Enum.UserInputType.Touch or i.UserInputType==Enum.UserInputType.MouseButton1 then JV=Vector2.zero K.Position=UDim2.new(0.5,-KS/2,0.5,-KS/2)end end)

local function stopFly()
	FLY,FC=false,false
	J.Visible=false
	if LV then LV:Destroy() LV=nil end
	if AO then AO:Destroy() AO=nil end
	if CN then CN:Disconnect() CN=nil end
	JV=Vector2.zero
	K.Position=UDim2.new(0.5,-KS/2,0.5,-KS/2)
end

local function goFly(rt,spd)
	stopFly()
	if not rt then return false end
	LV=Instance.new("LinearVelocity",rt)
	LV.MaxForce = math.huge
	LV.VectorVelocity = Vector3.zero
	LV.RelativeTo = Enum.ActuatorRelativeTo.World
	LV.Attachment0 = Instance.new("Attachment", rt)
	AO=Instance.new("AlignOrientation",rt)
	AO.MaxTorque = math.huge
	AO.MaxAngularVelocity = 1000
	AO.Responsiveness = 50
	AO.RigidityEnabled = true
	AO.Mode = Enum.OrientationAlignmentMode.OneAttachment
	AO.CFrame = rt.CFrame
	J.Visible=true
	CN=RS.RenderStepped:Connect(function()
		if not rt.Parent then stopFly() return end
		local cam2=workspace.CurrentCamera
		local v=Vector3.zero
		if UIS:IsKeyDown(Enum.KeyCode.W)then v+=cam2.CFrame.LookVector end
		if UIS:IsKeyDown(Enum.KeyCode.S)then v-=cam2.CFrame.LookVector end
		if UIS:IsKeyDown(Enum.KeyCode.A)then v-=cam2.CFrame.RightVector end
		if UIS:IsKeyDown(Enum.KeyCode.D)then v+=cam2.CFrame.RightVector end
		if UIS:IsKeyDown(Enum.KeyCode.Space)then v+=Vector3.new(0,1,0)end
		if UIS:IsKeyDown(Enum.KeyCode.LeftControl)then v-=Vector3.new(0,1,0)end
		v+=cam2.CFrame.LookVector*(-JV.Y)+cam2.CFrame.RightVector*(JV.X)
		LV.VectorVelocity=v.Magnitude>0 and v.Unit*spd or Vector3.zero
		AO.CFrame=cam2.CFrame
	end)
	return true
end

-- ============================================================
-- 🐱 SPEED
-- ============================================================
local SG=nil local LV_S,CN_S=nil,nil
local function stopSpeed()
	if LV_S then LV_S:Destroy() LV_S=nil end
	if CN_S then CN_S:Disconnect() CN_S=nil end
end
local function startSpeed()
	stopSpeed()
	local c=LP.Character if not c then return end
	local hrp=c:FindFirstChild("HumanoidRootPart")
	local h=c:FindFirstChildOfClass("Humanoid")
	if not hrp or not h then return end
	LV_S=Instance.new("LinearVelocity",hrp)
	LV_S.MaxForce = math.huge
	LV_S.VectorVelocity = Vector3.zero
	LV_S.RelativeTo = Enum.ActuatorRelativeTo.World
	LV_S.Attachment0 = Instance.new("Attachment", hrp)
	CN_S=RS.RenderStepped:Connect(function()
		if not hrp.Parent or not h.Parent then stopSpeed() return end
		if not SPD_ON2 then return end
		if h.WalkSpeed~=SPD_VAL then h.WalkSpeed=SPD_VAL end
		local cam2=workspace.CurrentCamera
		local moveDir=Vector3.zero
		if UIS:IsKeyDown(Enum.KeyCode.W)then moveDir+=cam2.CFrame.LookVector end
		if UIS:IsKeyDown(Enum.KeyCode.S)then moveDir-=cam2.CFrame.LookVector end
		if UIS:IsKeyDown(Enum.KeyCode.A)then moveDir-=cam2.CFrame.RightVector end
		if UIS:IsKeyDown(Enum.KeyCode.D)then moveDir+=cam2.CFrame.RightVector end
		moveDir+=cam2.CFrame.LookVector*(-JV.Y)+cam2.CFrame.RightVector*(JV.X)
		local horizontal=Vector3.new(moveDir.X,0,moveDir.Z)
		if horizontal.Magnitude>0.1 then
			if not LV_S or not LV_S.Parent then
				LV_S=Instance.new("LinearVelocity",hrp)
				LV_S.MaxForce = math.huge
				LV_S.RelativeTo = Enum.ActuatorRelativeTo.World
				LV_S.Attachment0 = Instance.new("Attachment", hrp)
			end
			LV_S.VectorVelocity=horizontal.Unit*SPD_VAL
		else
			if LV_S then LV_S:Destroy() LV_S=nil end
		end
	end)
end
local function aplicarSpeed()
	local c=LP.Character if not c then return end
	local h=c:FindFirstChildOfClass("Humanoid")
	if not h then return end
	if SPD_ON2 then h.WalkSpeed=SPD_VAL startSpeed()
	else h.WalkSpeed=16 stopSpeed() end
end

-- 🐛 FIX #2: NOCLIP ahora restaura CanCollide al apagarse
local noclipOriginal = {}
task.spawn(function()
	while G.Parent do
		if LP.Character then
			if NOCLIP then
				for _, part in ipairs(LP.Character:GetDescendants()) do
					if part:IsA("BasePart") then
						if noclipOriginal[part] == nil then
							noclipOriginal[part] = part.CanCollide
						end
						part.CanCollide = false
					end
				end
			else
				for part, orig in pairs(noclipOriginal) do
					if part and part.Parent then
						pcall(function() part.CanCollide = orig end)
					end
				end
				noclipOriginal = {}
			end
		end
		task.wait(0.1)
	end
end)

-- INFINITE JUMP
UIS.JumpRequest:Connect(function()
	if INFJUMP and LP.Character then
		local hum = LP.Character:FindFirstChildOfClass("Humanoid")
		if hum then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
	end
end)

-- GUI Speed
local function crearSpeedGUI()
	if SG then SG:Destroy() SG=nil end
	SG=mk("Frame",{Size=UDim2.new(0,300,0,190),Position=UDim2.new(0.5,-150,0.3,-95),BackgroundColor3=BLACK_CARD,BorderSizePixel=0,Active=true,Draggable=true,ZIndex=70},G,UDim.new(0,16))
	stroke(SG,GREEN_NEON,2.5)
	mk("TextLabel",{Size=UDim2.new(1,0,0,36),BackgroundTransparency=1,Text="🐱 SPEED GATITO 🐱",TextColor3=GREEN_NEON,TextSize=15,Font=Enum.Font.Code,ZIndex=71},SG)
	local SV=mk("TextLabel",{Size=UDim2.new(1,0,0,22),Position=UDim2.new(0,0,0,52),BackgroundTransparency=1,Text="⚡ VELOCIDAD: "..SPD_VAL,TextColor3=GOLD,TextSize=13,Font=Enum.Font.Code,ZIndex=71},SG)
	local SB3=mk("Frame",{Size=UDim2.new(0,240,0,10),Position=UDim2.new(0.5,-120,0,86),BackgroundColor3=BLACK_SOFT,BorderSizePixel=0,ZIndex=71},SG,UDim.new(1,0))
	stroke(SB3,GREEN_DARK,1.5)
	local SF3=mk("Frame",{Size=UDim2.new((SPD_VAL-16)/34,0,1,0),BackgroundColor3=GREEN_NEON,BorderSizePixel=0,ZIndex=72},SB3,UDim.new(1,0))
	local KNOB3=mk("Frame",{Size=UDim2.new(0,22,0,22),Position=UDim2.new((SPD_VAL-16)/34,-11,0.5,-11),BackgroundColor3=GREEN_NEON,BorderSizePixel=0,ZIndex=73},SB3,UDim.new(1,0))
	stroke(KNOB3,WHITE,2)
	local AB=mk("TextButton",{Size=UDim2.new(0,220,0,36),Position=UDim2.new(0.5,-110,0,120),BackgroundColor3=SPD_ON2 and GREEN_DARK or BLACK_SOFT,BorderSizePixel=0,Text=SPD_ON2 and "🐱 GATITO: ON" or "🐱 GATITO: OFF",TextColor3=SPD_ON2 and WHITE or GRAY,TextSize=12,Font=Enum.Font.Code,AutoButtonColor=false,ZIndex=71},SG,UDim.new(0,10))
	stroke(AB,GREEN_NEON,1.5)
	local XB=mk("TextButton",{Size=UDim2.new(0,40,0,30),Position=UDim2.new(1,-48,0,4),BackgroundColor3=RED_DARK,BorderSizePixel=0,Text="✖",TextColor3=WHITE,TextSize=12,Font=Enum.Font.Code,AutoButtonColor=false,ZIndex=71},SG,UDim.new(0,6))
	stroke(XB,RED_NEON,1)
	XB.MouseButton1Click:Connect(function() SG:Destroy() SG=nil end)
	local dg3=false
	local function su3(i)
		local p=math.clamp((i.Position.X-SB3.AbsolutePosition.X)/SB3.AbsoluteSize.X,0,1)
		SF3.Size=UDim2.new(p,0,1,0)
		KNOB3.Position=UDim2.new(p,-11,0.5,-11)
		SPD_VAL=math.floor(16+p*34)
		SV.Text="⚡ VELOCIDAD: "..SPD_VAL
		if SPD_ON2 then
			local c=LP.Character
			if c then local h=c:FindFirstChildOfClass("Humanoid") if h then h.WalkSpeed=SPD_VAL end end
		end
	end
	SB3.InputBegan:Connect(function(i) if i.UserInputType.Name:find("Mouse") or i.UserInputType==Enum.UserInputType.Touch then dg3=true su3(i) end end)
	SB3.InputEnded:Connect(function(i) if i.UserInputType.Name:find("Mouse") or i.UserInputType==Enum.UserInputType.Touch then dg3=false end end)
	UIS.InputChanged:Connect(function(i) if dg3 then su3(i) end end)
	AB.MouseButton1Click:Connect(function()
		SPD_ON2=not SPD_ON2
		if SPD_ON2 then AB.Text="🐱 GATITO: ON" AB.BackgroundColor3=GREEN_DARK AB.TextColor3=WHITE aplicarSpeed()
		else AB.Text="🐱 GATITO: OFF" AB.BackgroundColor3=BLACK_SOFT AB.TextColor3=GRAY aplicarSpeed() end
	end)
end

-- ============================================================
-- 🎯 AIMBOT — LÓGICA
-- ============================================================
local cam = workspace.CurrentCamera

local FOV_FRAME = nil
local FOV_STROKE = nil
local function crearFOVFrame()
	if FOV_FRAME then FOV_FRAME:Destroy() FOV_FRAME = nil end
	if FOV_STROKE then FOV_STROKE:Destroy() FOV_STROKE = nil end
	FOV_FRAME = mk("Frame", {
		Size = UDim2.new(0, AIM_FOV*2, 0, AIM_FOV*2),
		Position = UDim2.new(0.5, -AIM_FOV, 0.5, -AIM_FOV),
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
		Visible = false,
		ZIndex = 5,
	}, G, UDim.new(1, 0))
	FOV_STROKE = Instance.new("UIStroke", FOV_FRAME)
	FOV_STROKE.Color = RED_NEON
	FOV_STROKE.Thickness = 2
	FOV_STROKE.Transparency = 0.4
	FOV_STROKE.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
end

local function updateFOVVisual()
	if not FOV_FRAME then return end
	local size = AIM_FOV * 2
	FOV_FRAME.Size = UDim2.new(0, size, 0, size)
	FOV_FRAME.Position = UDim2.new(0.5, -AIM_FOV, 0.5, -AIM_FOV)
	FOV_FRAME.Visible = AIM
end

local function getEnemigos()
	local lista = {}
	local myChar = LP.Character
	for _, pl in ipairs(P:GetPlayers()) do
		if pl ~= LP and pl.Character then
			local hrp = pl.Character:FindFirstChild("HumanoidRootPart")
			local hum = pl.Character:FindFirstChildOfClass("Humanoid")
			if hrp and hum and hum.Health > 0 then
				if not AIM_TEAM or esEnemigo(pl) then
					local screenPos, onScreen = cam:WorldToViewportPoint(hrp.Position)
					if onScreen and screenPos.Z > 0 then
						local center = Vector2.new(cam.ViewportSize.X/2, cam.ViewportSize.Y/2)
						local dist = (Vector2.new(screenPos.X, screenPos.Y) - center).Magnitude
						if dist <= AIM_FOV then
							local visible = true
							if AIM_WALLCHECK then
								local rayParams = RaycastParams.new()
								local filtros = {cam}
								if myChar then table.insert(filtros, myChar) end
								if pl.Character then table.insert(filtros, pl.Character) end
								rayParams.FilterDescendantsInstances = filtros
								rayParams.FilterType = Enum.RaycastFilterType.Exclude
								local dir = hrp.Position - cam.CFrame.Position
								local result = workspace:Raycast(cam.CFrame.Position, dir, rayParams)
								if result and result.Instance then
									visible = false
								end
							end
							if visible then
								table.insert(lista, {pl = pl, hrp = hrp, dist = dist})
							end
						end
					end
				end
			end
		end
	end
	table.sort(lista, function(a, b) return a.dist < b.dist end)
	return lista
end

local function aimLoop()
	if not AIM then return end
	if not LP.Character then return end
	local enemigos = getEnemigos()
	if #enemigos == 0 then
		AIM_TARGET = nil
		return
	end
	AIM_TARGET = enemigos[1]
	local alpha = math.clamp(1 - AIM_SMOOTH, 0.05, 1)
	local targetCF = CFrame.new(cam.CFrame.Position, AIM_TARGET.hrp.Position)
	cam.CFrame = cam.CFrame:Lerp(targetCF, alpha)
	if AIM_DEBUG then
		print("[AIM] target:", AIM_TARGET.pl.Name, "dist:", math.floor(AIM_TARGET.dist))
	end
end

local function stopAim()
	AIM = false
	AIM_TARGET = nil
	pcall(function()
		RS:UnbindFromRenderStep(AIM_BIND_NAME)
	end)
	if FOV_FRAME then FOV_FRAME.Visible = false end
	if AIM_DEBUG then print("[AIM] STOPPED") end
end

local function startAim()
	stopAim()
	crearFOVFrame()
	AIM = true
	updateFOVVisual()
	pcall(function()
		RS:UnbindFromRenderStep(AIM_BIND_NAME)
	end)
	RS:BindToRenderStep(AIM_BIND_NAME, Enum.RenderPriority.Camera.Value + 1, aimLoop)
	if AIM_DEBUG then print("[AIM] STARTED") end
end

-- ============================================================
-- 🎯 AIMBOT — PANEL DE CONFIG
-- ============================================================
local AIM_GUI = nil
local function crearAimGUI()
	if AIM_GUI then AIM_GUI:Destroy() AIM_GUI = nil end
	AIM_GUI = mk("Frame",{Size=UDim2.new(0,300,0,280),Position=UDim2.new(0.5,-150,0.2,-140),BackgroundColor3=BLACK_CARD,BorderSizePixel=0,Active=true,Draggable=true,ZIndex=80},G,UDim.new(0,16))
	stroke(AIM_GUI,RED_NEON,2.5)
	mk("TextLabel",{Size=UDim2.new(1,0,0,36),BackgroundTransparency=1,Text="🎯 AIMBOT CONFIG 🎯",TextColor3=RED_NEON,TextSize=15,Font=Enum.Font.Code,ZIndex=81},AIM_GUI)
	local XB2=mk("TextButton",{Size=UDim2.new(0,40,0,30),Position=UDim2.new(1,-48,0,4),BackgroundColor3=RED_DARK,BorderSizePixel=0,Text="✖",TextColor3=WHITE,TextSize=12,Font=Enum.Font.Code,AutoButtonColor=false,ZIndex=81},AIM_GUI,UDim.new(0,6))
	stroke(XB2,RED_NEON,1)
	XB2.MouseButton1Click:Connect(function() AIM_GUI:Destroy() AIM_GUI=nil end)

	local dbgBtn = mk("TextButton",{Size=UDim2.new(1,-20,0,28),Position=UDim2.new(0,10,0,42),BackgroundColor3=AIM_DEBUG and GREEN_DARK or BLACK_SOFT,BorderSizePixel=0,Text=AIM_DEBUG and "🐞 DEBUG: ON" or "🐞 DEBUG: OFF",TextColor3=AIM_DEBUG and WHITE or GRAY,TextSize=11,Font=Enum.Font.Code,AutoButtonColor=false,ZIndex=81},AIM_GUI,UDim.new(0,6))
	stroke(dbgBtn,GREEN_NEON,1.5)
	dbgBtn.MouseButton1Click:Connect(function()
		AIM_DEBUG = not AIM_DEBUG
		if AIM_DEBUG then dbgBtn.Text="🐞 DEBUG: ON" dbgBtn.BackgroundColor3=GREEN_DARK dbgBtn.TextColor3=WHITE
		else dbgBtn.Text="🐞 DEBUG: OFF" dbgBtn.BackgroundColor3=BLACK_SOFT dbgBtn.TextColor3=GRAY end
	end)

	local fovLabel = mk("TextLabel",{Size=UDim2.new(1,0,0,20),Position=UDim2.new(0,10,0,78),BackgroundTransparency=1,Text="🎯 FOV: "..AIM_FOV,TextColor3=GOLD,TextSize=12,Font=Enum.Font.Code,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=81},AIM_GUI)
	local fovBG = mk("Frame",{Size=UDim2.new(1,-20,0,8),Position=UDim2.new(0,10,0,102),BackgroundColor3=BLACK_SOFT,BorderSizePixel=0,ZIndex=81},AIM_GUI,UDim.new(1,0))
	stroke(fovBG,GREEN_DARK,1.5)
	local fovFill = mk("Frame",{Size=UDim2.new((AIM_FOV-10)/80,0,1,0),BackgroundColor3=RED_NEON,BorderSizePixel=0,ZIndex=82},fovBG,UDim.new(1,0))
	local fovKnob = mk("Frame",{Size=UDim2.new(0,18,0,18),Position=UDim2.new((AIM_FOV-10)/80,-9,0.5,-9),BackgroundColor3=RED_NEON,BorderSizePixel=0,ZIndex=83},fovBG,UDim.new(1,0))
	stroke(fovKnob,WHITE,2)
	local fovDrag = false
	local function updateFov(i)
		local p = math.clamp((i.Position.X - fovBG.AbsolutePosition.X)/fovBG.AbsoluteSize.X, 0, 1)
		AIM_FOV = math.floor(10 + p*80)
		fovFill.Size = UDim2.new(p,0,1,0)
		fovKnob.Position = UDim2.new(p,-9,0.5,-9)
		fovLabel.Text = "🎯 FOV: "..AIM_FOV
		updateFOVVisual()
	end
	fovBG.InputBegan:Connect(function(i) if i.UserInputType.Name:find("Mouse") or i.UserInputType==Enum.UserInputType.Touch then fovDrag=true updateFov(i) end end)
	fovBG.InputEnded:Connect(function(i) if i.UserInputType.Name:find("Mouse") or i.UserInputType==Enum.UserInputType.Touch then fovDrag=false end end)
	UIS.InputChanged:Connect(function(i) if fovDrag then updateFov(i) end end)

	local smLabel = mk("TextLabel",{Size=UDim2.new(1,0,0,20),Position=UDim2.new(0,10,0,128),BackgroundTransparency=1,Text=string.format("🌊 SMOOTH: %.2f", AIM_SMOOTH),TextColor3=GOLD,TextSize=12,Font=Enum.Font.Code,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=81},AIM_GUI)
	local smBG = mk("Frame",{Size=UDim2.new(1,-20,0,8),Position=UDim2.new(0,10,0,152),BackgroundColor3=BLACK_SOFT,BorderSizePixel=0,ZIndex=81},AIM_GUI,UDim.new(1,0))
	stroke(smBG,GREEN_DARK,1.5)
	local smFill = mk("Frame",{Size=UDim2.new(AIM_SMOOTH,0,1,0),BackgroundColor3=RED_NEON,BorderSizePixel=0,ZIndex=82},smBG,UDim.new(1,0))
	local smKnob = mk("Frame",{Size=UDim2.new(0,18,0,18),Position=UDim2.new(AIM_SMOOTH,-9,0.5,-9),BackgroundColor3=RED_NEON,BorderSizePixel=0,ZIndex=83},smBG,UDim.new(1,0))
	stroke(smKnob,WHITE,2)
	local smDrag = false
	local function updateSm(i)
		local p = math.clamp((i.Position.X - smBG.AbsolutePosition.X)/smBG.AbsoluteSize.X, 0, 1)
		AIM_SMOOTH = math.floor(p*100)/100
		smFill.Size = UDim2.new(p,0,1,0)
		smKnob.Position = UDim2.new(p,-9,0.5,-9)
		smLabel.Text = string.format("🌊 SMOOTH: %.2f", AIM_SMOOTH)
	end
	smBG.InputBegan:Connect(function(i) if i.UserInputType.Name:find("Mouse") or i.UserInputType==Enum.UserInputType.Touch then smDrag=true updateSm(i) end end)
	smBG.InputEnded:Connect(function(i) if i.UserInputType.Name:find("Mouse") or i.UserInputType==Enum.UserInputType.Touch then smDrag=false end end)
	UIS.InputChanged:Connect(function(i) if smDrag then updateSm(i) end end)

	local wcBtn = mk("TextButton",{Size=UDim2.new(0,130,0,34),Position=UDim2.new(0,10,0,178),BackgroundColor3=AIM_WALLCHECK and GREEN_DARK or BLACK_SOFT,BorderSizePixel=0,Text=AIM_WALLCHECK and "🧱 WALL: ON" or "🧱 WALL: OFF",TextColor3=AIM_WALLCHECK and WHITE or GRAY,TextSize=11,Font=Enum.Font.Code,AutoButtonColor=false,ZIndex=81},AIM_GUI,UDim.new(0,8))
	stroke(wcBtn,GREEN_NEON,1.5)
	wcBtn.MouseButton1Click:Connect(function()
		AIM_WALLCHECK = not AIM_WALLCHECK
		if AIM_WALLCHECK then wcBtn.Text="🧱 WALL: ON" wcBtn.BackgroundColor3=GREEN_DARK wcBtn.TextColor3=WHITE
		else wcBtn.Text="🧱 WALL: OFF" wcBtn.BackgroundColor3=BLACK_SOFT wcBtn.TextColor3=GRAY end
	end)

	local teamBtn = mk("TextButton",{Size=UDim2.new(0,130,0,34),Position=UDim2.new(1,-140,0,178),BackgroundColor3=AIM_TEAM and GREEN_DARK or BLACK_SOFT,BorderSizePixel=0,Text=AIM_TEAM and "🌲 ENEMIGOS" or "👥 TODOS",TextColor3=AIM_TEAM and WHITE or GRAY,TextSize=11,Font=Enum.Font.Code,AutoButtonColor=false,ZIndex=81},AIM_GUI,UDim.new(0,8))
	stroke(teamBtn,GREEN_NEON,1.5)
	teamBtn.MouseButton1Click:Connect(function()
		AIM_TEAM = not AIM_TEAM
		if AIM_TEAM then teamBtn.Text="🌲 ENEMIGOS" teamBtn.BackgroundColor3=GREEN_DARK teamBtn.TextColor3=WHITE
		else teamBtn.Text="👥 TODOS" teamBtn.BackgroundColor3=BLACK_SOFT teamBtn.TextColor3=GRAY end
	end)

	mk("TextLabel",{Size=UDim2.new(1,-20,0,30),Position=UDim2.new(0,10,1,-38),BackgroundTransparency=1,Text="Tecla E = mantener para apuntar\nSmooth 0 = instant / Smooth 1 = lento\nFOV máximo: 90",TextColor3=GRAY,TextSize=10,Font=Enum.Font.Code,TextWrapped=true,ZIndex=81},AIM_GUI)
end

-- ============================================================
-- 🌲 HITBOX EXPANDER — v2 FIXED
-- ============================================================
local hitboxConns = {}
local espHighlights = {}
local hitboxOriginal = {}

local function guardarOriginal(pl, char)
	if hitboxOriginal[pl] then return end
	local data = {parts = {}, hrp = nil}
	for _, part in ipairs(char:GetDescendants()) do
		if part:IsA("BasePart") and part.Name ~= "HumanoidRootPart" then
			data.parts[part] = {
				size = part.Size,
				transparency = part.Transparency,
				material = part.Material,
				color = part.Color,
			}
		end
	end
	local hrp = char:FindFirstChild("HumanoidRootPart")
	if hrp then
		data.hrp = {size = hrp.Size}
	end
	hitboxOriginal[pl] = data
end

local function restaurarHitbox(pl)
	local data = hitboxOriginal[pl]
	if not data then return end
	for part, info in pairs(data.parts) do
		if part and part.Parent then
			pcall(function()
				part.Size = info.size
				part.Transparency = info.transparency
				part.Material = info.material
				part.Color = info.color
			end)
		end
	end
	local char = pl.Character
	if char and data.hrp then
		local hrp = char:FindFirstChild("HumanoidRootPart")
		if hrp then
			pcall(function() hrp.Size = data.hrp.size end)
		end
	end
	hitboxOriginal[pl] = nil
end

local function applyHitboxToChar(pl, char)
	if pl == LP or not char then return end
	local hrp = char:FindFirstChild("HumanoidRootPart") or char:WaitForChild("HumanoidRootPart", 5)
	if not hrp then return end
	if hitboxConns[pl] and hitboxConns[pl].conn then
		hitboxConns[pl].conn:Disconnect()
		hitboxConns[pl] = nil
	end
	if not HB then return end
	local conn
	conn = RS.Heartbeat:Connect(function()
		if not char.Parent or not hrp.Parent or char ~= pl.Character then
			conn:Disconnect()
			if hitboxConns[pl] and hitboxConns[pl].conn == conn then hitboxConns[pl] = nil end
			restaurarHitbox(pl)
			if HB and pl.Character then
				task.wait(0.3)
				if HB and pl.Character then applyHitboxToChar(pl, pl.Character) end
			end
			return
		end
		if HB and esEnemigo(pl) then
			guardarOriginal(pl, char)
			local data = hitboxOriginal[pl]
			if not data then return end
			local factor = Sz / 2
			for part, orig in pairs(data.parts) do
				if part and part.Parent then
					local newSize = Vector3.new(orig.size.X * factor, orig.size.Y * factor, orig.size.Z * factor)
					if part.Size ~= newSize then part.Size = newSize end
					if orig.transparency < 0.5 then
						if part.Material ~= Enum.Material.Neon then part.Material = Enum.Material.Neon end
						if part.Color ~= RED_NEON then part.Color = RED_NEON end
					end
				end
			end
			if data.hrp then
				local newHrpSize = Vector3.new(data.hrp.size.X * factor, data.hrp.size.Y * factor, data.hrp.size.Z * factor)
				if hrp.Size ~= newHrpSize then hrp.Size = newHrpSize end
			end
		else
			if hitboxOriginal[pl] then
				restaurarHitbox(pl)
			end
		end
	end)
	hitboxConns[pl] = {conn = conn, char = char, hrp = hrp}
end

local MAX_HIGHLIGHTS = 255
local function contarHighlights()
	local count = 0
	for _ in pairs(espHighlights) do count = count + 1 end
	return count
end

local function applyESPToChar(pl, char)
	if pl == LP or not char then return end
	if espHighlights[pl] then espHighlights[pl]:Destroy() espHighlights[pl] = nil end
	HL[pl] = nil
	if not ESP or not esEnemigo(pl) then return end
	if contarHighlights() >= MAX_HIGHLIGHTS then
		warn("[ESP] Límite de Highlights alcanzado ("..MAX_HIGHLIGHTS..")")
		return
	end
	local hl = mk("Highlight", {Adornee=char,FillColor=RED_NEON,OutlineColor=RED_NEON,FillTransparency=0.4,OutlineTransparency=0}, char)
	espHighlights[pl] = hl
	HL[pl] = hl
end

local function setupPlayer(pl)
	if pl == LP then return end
	if pl.Character then applyHitboxToChar(pl, pl.Character) applyESPToChar(pl, pl.Character) end
	pl.CharacterAdded:Connect(function(char) task.wait(0.5) applyHitboxToChar(pl, char) applyESPToChar(pl, char) end)
	pl:GetPropertyChangedSignal("Team"):Connect(function()
		if pl.Character then
			applyESPToChar(pl, pl.Character)
			if not esEnemigo(pl) and hitboxOriginal[pl] then
				restaurarHitbox(pl)
			end
		end
	end)
end
for _, pl in ipairs(P:GetPlayers()) do setupPlayer(pl) end
P.PlayerAdded:Connect(setupPlayer)
P.PlayerRemoving:Connect(function(pl)
	if hitboxConns[pl] and hitboxConns[pl].conn then hitboxConns[pl].conn:Disconnect() hitboxConns[pl] = nil end
	if espHighlights[pl] then espHighlights[pl]:Destroy() espHighlights[pl] = nil end
	restaurarHitbox(pl)
	HL[pl] = nil
end)

-- ============================================================
-- 🔘 CONEXIONES
-- ============================================================
local function tgCard(btn, on, accent)
	if on then
		btn.Text = "ON"
		btn.BackgroundColor3 = accent
		btn.TextColor3 = BLACK
	else
		btn.Text = "OFF"
		btn.BackgroundColor3 = BLACK_SOFT
		btn.TextColor3 = GRAY
	end
end

btnHB.MouseButton1Click:Connect(function()
	HB = not HB
	tgCard(btnHB, HB, RED_NEON)
	for _, pl in ipairs(P:GetPlayers()) do
		if pl ~= LP and pl.Character then applyHitboxToChar(pl, pl.Character) end
	end
	if not HB then
		for pl, _ in pairs(hitboxOriginal) do restaurarHitbox(pl) end
	end
end)
btnESP.MouseButton1Click:Connect(function()
	ESP = not ESP
	tgCard(btnESP, ESP, GREEN_NEON)
	for _, pl in ipairs(P:GetPlayers()) do
		if pl ~= LP and pl.Character then applyESPToChar(pl, pl.Character) end
	end
	if not ESP then for pl, h in pairs(espHighlights) do h:Destroy() espHighlights[pl] = nil HL[pl] = nil end end
end)

btnAIM.MouseButton1Click:Connect(function()
	if AIM then
		stopAim()
		tgCard(btnAIM, false, RED_NEON)
	else
		startAim()
		tgCard(btnAIM, true, RED_NEON)
	end
end)
cardAIMCFG.MouseButton1Click:Connect(function() crearAimGUI() end)

UIS.InputBegan:Connect(function(input, gp)
	if gp then return end
	if input.KeyCode == Enum.KeyCode.E and not AIM then
		startAim()
		tgCard(btnAIM, true, RED_NEON)
	end
end)
UIS.InputEnded:Connect(function(input)
	if input.KeyCode == Enum.KeyCode.E and AIM then
		stopAim()
		tgCard(btnAIM, false, RED_NEON)
	end
end)

btnFLY.MouseButton1Click:Connect(function()
	if FLY then stopFly() tgCard(btnFLY, false, GREEN_NEON)
	else local c = LP.Character FLY = goFly(c and c:FindFirstChild("HumanoidRootPart"), 60) tgCard(btnFLY, FLY, GREEN_NEON) end
	tgCard(btnFC, false, GREEN_NEON)
end)
btnFC.MouseButton1Click:Connect(function()
	if FC then stopFly() tgCard(btnFC, false, GREEN_NEON)
	else
		local c = LP.Character
		local h = c and c:FindFirstChildOfClass("Humanoid")
		local s = h and h.SeatPart
		local m = s and s:FindFirstAncestorOfClass("Model")
		FC = goFly(m and (m.PrimaryPart or m:FindFirstChildWhichIsA("BasePart", true)), 80)
		tgCard(btnFC, FC, GREEN_NEON)
	end
	tgCard(btnFLY, false, GREEN_NEON)
end)
btnSPD.MouseButton1Click:Connect(function() crearSpeedGUI() end)
btnNOCLIP.MouseButton1Click:Connect(function() NOCLIP = not NOCLIP tgCard(btnNOCLIP, NOCLIP, GREEN_NEON) end)
btnINF.MouseButton1Click:Connect(function() INFJUMP = not INFJUMP tgCard(btnINF, INFJUMP, GREEN_NEON) end)
btnSP.MouseButton1Click:Connect(function()
	SPB = not SPB
	if SPB then
		local c = LP.Character
		local h = c and c:FindFirstChild("HumanoidRootPart")
		if h then SP = h.CFrame tgCard(btnSP, true, GOLD) else SPB = false tgCard(btnSP, false, GOLD) end
	else SP = nil tgCard(btnSP, false, GOLD) end
end)

local dg = false
local function su(i)
	local p = math.clamp((i.Position.X - SB.AbsolutePosition.X)/SB.AbsoluteSize.X, 0, 1)
	SF.Size = UDim2.new(p, 0, 1, 0)
	KNOB.Position = UDim2.new(p, -10, 0.5, -10)
	Sz = math.floor(2 + p*6)
	SL.Text = "🌲 TAMAÑO DEL HITBOX: "..Sz
end
ST.InputBegan:Connect(function(i) if i.UserInputType.Name:find("Mouse") or i.UserInputType == Enum.UserInputType.Touch then dg = true su(i) end end)
ST.InputEnded:Connect(function(i) if i.UserInputType.Name:find("Mouse") or i.UserInputType == Enum.UserInputType.Touch then dg = false end end)
UIS.InputChanged:Connect(function(i) if dg then su(i) end end)

-- CERRAR
local function cerrarTodo()
	pcall(function()
		stopFly() stopSpeed() stopAim()
		if FOV_FRAME then FOV_FRAME:Destroy() FOV_FRAME = nil end
		if FOV_STROKE then FOV_STROKE:Destroy() FOV_STROKE = nil end
		pcall(function() RS:UnbindFromRenderStep(AIM_BIND_NAME) end)
		if AIM_GUI then AIM_GUI:Destroy() AIM_GUI = nil end
		for pl, info in pairs(hitboxConns) do if info.conn then info.conn:Disconnect() end end
		hitboxConns = {}
		for pl, h in pairs(espHighlights) do h:Destroy() end
		espHighlights = {}
		for pl, _ in pairs(hitboxOriginal) do restaurarHitbox(pl) end
		hitboxOriginal = {}
		HL = {}
		SPB, SP = false, nil
		SPD_ON2 = false
		NOCLIP, INFJUMP = false, false
		if SG then SG:Destroy() SG = nil end
		G:Destroy()
	end)
end
CL.MouseButton1Click:Connect(cerrarTodo)
XB_H.MouseButton1Click:Connect(cerrarTodo)

local minimizado = false
MINB.MouseButton1Click:Connect(function()
	minimizado = not minimizado
	CONTENT.Visible = not minimizado
	TABBAR.Visible = not minimizado
	SEP.Visible = not minimizado
	M.Size = minimizado and UDim2.new(0, PW, 0, 110) or UDim2.new(0, PW, 0, PH)
	MINB.Text = minimizado and "+" or "−"
end)

LP.CharacterAdded:Connect(function(c)
	stopFly() stopSpeed()
	tgCard(btnFLY, false, GREEN_NEON) tgCard(btnFC, false, GREEN_NEON)
	if SPD_ON2 then task.wait(0.5) aplicarSpeed() end
	if SPB and SP then
		local h = c:WaitForChild("HumanoidRootPart", 10)
		local hum = c:WaitForChild("Humanoid", 10)
		if h and hum then
			task.wait(1)
			h.CFrame = SP + Vector3.new(0, 3, 0)
			h.Velocity = Vector3.zero
			h.AssemblyLinearVelocity = Vector3.zero
		end
	end
end)

task.spawn(function()
	while M.Parent do
		local t = (math.sin(tick()*2.5)+1)/2
		T.TextColor3 = GREEN_NEON:Lerp(WHITE,t*0.4)
		task.wait(0.05)
	end
end)
