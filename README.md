
# swap-items-dota-2
#скрипт для нового ивента в доте и абуза сфер  на инвокере. Для подключения скрипта нужна программа autohotkey,сам  скрипт запускается от  имени администратора
#Requires AutoHotkey v2.0
#SingleInstance Force
SendMode "Event"
CoordMode "Mouse", "Screen"
SetMouseDelay -1
SetDefaultMouseSpeed 0
DllCall("winmm\timeBeginPeriod", "UInt", 1)   ; точность Sleep ~1 мс

; Для экрана 1920x1080. Если не попадает, замерьте клавишей F7.
Boots := [1293, 1010]      ; сапоги
Nullifier := [1293, 1055]  ; Nullifier
Delay := 12                ; пауза внутри перетаскивания, мс
Interval := 0              ; пауза между свапами, мс

running := false

Swap() {
    MouseMove Boots[1], Boots[2], 0
    Sleep Delay
    Click "down"
    Sleep Delay
    MouseMove Nullifier[1], Nullifier[2], 0
    Sleep Delay
    Click "up"
    Sleep Interval
}

Loop {
    if running && WinActive("ahk_exe dota2.exe")
        Swap()
    else
        Sleep 20
}

F8:: {
    global running
    running := !running
    ToolTip running ? "Свап: ВКЛ" : "Свап: ВЫКЛ"
    SetTimer () => ToolTip(), -1000
}

F7:: {
    MouseGetPos &x, &y
    A_Clipboard := x ", " y
    ToolTip "x=" x "  y=" y
    SetTimer () => ToolTip(), -2000
}

F9::ExitApp
