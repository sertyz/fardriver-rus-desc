# Гайд по всем настройкам Fardriver. Рабочий черновик.

#### Проблема:

1) Нет единого актуального мануала по всем настройкам.
2) Существующие мануалы могут ссылаться на разные платформы (ПК, мобильное приложение), разные версии настроечного ПО,  разные версии прошивки контроллера, разные аппаратные ревизии контроллера.
3) Часть существующих мануалов имеют плохой перевод с китайского на английский.

#### Задачи, которую решает этот гайд

1) Систематизировать достуный материал по контроллеру и его настройкам.

2) Разобраться, что означает и как работает каждая настройка.




#### Используемые источники:

1) Мобильное приложение для andoid, установочный пакет 南京远驱281-Signed.Apk

2) https://github.com/jackhumbert/fardriver-controllers/blob/main/MANUAL.md

3) Fardriver-controller-Manual.pdf (md5sum fb683f23cbff2a29599931031f2a37ad)

4) manual.pdf (md5sum f361262ba029b6b62414608d60ba1bee)

5) The-adjustment-instructions-of-the-control-parameters-of-the-Fardriver-controller-.pdf (md5sum 6228879b3b71e00d4ddcf383989fec35)

6) Dajotec NS Serial Controller Use Manual_V1.6_20250628.pdf (md5sum 7333119cf80978d4e809d336701300ef)

7) 20250708_225452.pdf  (md5sum e8f8be47bd944980cbab5a55c53496dc)

8) "Краткая инструкция по настройке" https://electrotransport.ru/index.php?msg=2221459

9) Fardriver-ND-Controller-instructions.pdf (md5sum fffcc164cd4ad7fee833859d2588cb0)

10) Ветка форума https://endless-sphere.com/sphere/threads/nanjing-far-driver-controllers.112177/

11) TG группы:

* https://t.me/electrogreen
* https://t.me/fardriver
* https://t.me/electro_devops

12) "FarDriverUserManual en.pdf" (md5sum dc565efa634a07eec8160a12720139ec)


##### 2do

Нужно продумать маркировку подтвержденого описания/алгоритмов параметра. Маркировать при подтверждении минимум из двух источников. Продумать наиболее удобный вид описания каждого параметра (таблица? нумерованный список?)


##### Введение



 За основу взяты названия настроек из приложения для андроид 南京远驱283-Signed.Apk
 Контроллер, с которым запускалось приложение "ModelType ND72450_14_A_HA82"
 Даже при неподключенном контроллере и после подключения к мобильному приложению названия параметров могут отличаться.
 
 В случае, если в источниках расходятся названия параметров, это указывается дополнительно.
 
 Текущая структура описания каждого параметра:

 * название параметра
 * краткое описание параметра
 * возможные значение, которые параметр может принимать
 * алгоритм работы, типовые значения, рекомендации


`Так отмечены параметры для приоритетного исследования`

---
---

#### - Parameters

AngleDetect

TempSensor

PhaseOffset

PolePairs

Motor Direction

RatedSpeed

RatedVoltage

RatedPower

MaxSpeed

BackSpeed

MaxLineCurr

MaxPhaseCurr

ThrottleResponse

Throttle Acc Step

* Скорость отклика на открытие ручки газа
* 16~224
* Чем выше значение, тем быстрее отклик на открытие газа. 64 - типовое значение для мото

BoostLineCurr

BoostPhaseCurr

PhaseExchange

ECOAccCoeff

Weak Character

WeakResponse

Throttle Dec Step

* Скорость отклика на сброс газа
* 16~224
* Чем выше значение, тем быстрее?? отклик на сброс газа. 128 - типовое значение для мото

Release Throttle

Throttle Low

Throttle High

#### - Ratios in Speed

[xxx~xxxx] RPM

LD

LQ

FAIF

LimitSpeed

#### - Ratios in Gear

LowSpeedLineRatio

MidSpeedLineRatio

LowSpeedPhaseRatio

MidSpeedPhaseRatio

LowSpeed

MiddleSpeed

#### - Energy Regenerate

StopBackCurr

MaxBackCurr

Batt RatedCapacity

FreeThrottle

Brake Voltage

[xxx~xxxx] RPM

#### - Functions

Boost Pin

Cruise Pin

SideStand Pin

Pause Pin

Forward Pin

Backward Pin

Highspeed Pin

LowSpeed Pin

Charge Pin

Anti-theft Pin

Seat Pin

SpeedLimit Pin

Switch Voltage Pin

Repair Pin

BoostTime

BoostRelease

HighLowSpeed

Puse RE

EmptyRun

`SlowDown`

Gear

Brake

PC13

Park

Follow

#### - Display

Speed Pulses

SpdPulseNum

SpeedoMeter

AnalogSpeedCoeff

CAN

CAN Detect

CAN Baud

TorqueCoeff

Step

Stop

SpecialFrame

PULSE

SQH

DATA0

DATA1

SEC[0~7]

PPosition

BCPosition

HbarPostition

FDPosition

CurrentCoeff

ByteOption

WheelWidth

WheelRation

WheelR

GearRatio

#### - Protect

OverVolProtect

OverVolRestore

LowVolProtect

LowVolRestore

MotorTempProtect

MotorTempRestore

ControllerTempProtect

ControllerTempRestore

0 BattCoeff

Full BattCoeff

ThrottleLost

ThrottleInsert

BackP_Time

ReleaseToSeat

BlockTime

ParkTime

LmtSpdStartCap

LmtSpdMinCap

LmtSpdMaxCoeff

TurtleSpeedCurrCoeff

BattSignal

LowVol Way

IntRes

TempCoeff

#### - PID Paras

AN

LM

StartKI

StartKC

MidKI

MidKC

MaxKI

MaxKC

SpeedKI

SpeedKP

MOE

CurveTime

#### - Product

ReCurrRatio

FwReRatio

VolSelectRatio

WeakCurrCoeff

Re Acc

AlarmDelay

RelayDelay

RelayOut

BCEnable

SeatEnable

PEnable

AutoBackPEnable

CruiseEnable

EABSEnable

PushEnable

ForseAntiTheft

OverSpeedAlarm

BrakeStillPark

RememberGear

BackEnable

RelayDelay1S

0SpeedSwitch

Startls

FollowSpeed

Curr-Anti-theft

Anti-theft Pulse

Temp 70

Fast RE

InverseTime

`SlowDownRpm`

`SlowDownCoeff`

RXD

LearnThrottle

LearnVolLow

LearnVolHigh

DeepWeak

Protocol485

#### - FixedParas

LineCurrCoeff

BattVoltage

PhaseCoeffA

PhaseCoeffB

PhseAZero

PhseCZero

TempCoeff

VoltageCoeff

Save Times




