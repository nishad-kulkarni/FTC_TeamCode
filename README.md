# FTC TeamCode - ZeroPoint Robotics

Java code for the ZeroPoint Robotics FTC robot, written by Nishad Kulkarni (lead programmer). This is an FTC SDK TeamCode project; the OpModes are in `TeamCode/src/main/java/org/firstinspires/ftc/teamcode/`.

## Robot hardware (as configured in code)
| Hardware name | Part |
|---|---|
| top_left, bottom_left, top_right, bottom_right | Mecanum drive motors |
| intakeMotor | Intake |
| shootMotor | Shooter (DcMotorEx, uses encoder velocity control) |
| geckoWheel | Feed wheel into the shooter |
| Battery voltage sensor | Read for telemetry |

## OpModes
- **MoveAuto** (`Autonomous1.java`): a timed autonomous. Drives forward for 1.0 s at 60% power, then turns in place for 2.0 s. It uses no sensors yet.
- **Mecanum Drive (Shooter Encoder)** (`IterativeMecanumDriveEncoder.java`): main TeleOp. Mecanum driving with a speed cap and slow mode. The shooter holds a target speed using its encoder, and the feed wheel only runs once the shooter is within tolerance (or while A is held).
- **IterativeMecanumDrive** (`IterativeMecanumDrive.java`): TeleOp variant without shooter encoder control.

## Controls (gamepad 2)
- Left stick: drive and strafe. Right stick: rotate.
- Hold right bumper: slow mode (25% speed).
- Right trigger: spin the shooter to target velocity and feed once at speed. Hold A to feed anyway.
- Left trigger: intake. Left bumper: reverse the intake (outtake).

## Tuned values (`RobotConstants.java`)
All tuned numbers are in one file so TeleOp and autonomous share them.
| Constant | Value | Purpose |
|---|---|---|
| DRIVE_SPEED / SLOW_SPEED | 0.5 / 0.25 | Normal and precision speed caps |
| STRAFE_GAIN | 1.1 | Compensates for mecanum strafing weaker than driving |
| BACK_LEFT_TRIM | 1.5 | Extra power for the back-left motor |
| SHOOTER_TARGET_TPS | 1900 | Shooter speed in encoder ticks per second |
| SHOOTER_TOLERANCE | 0.05 | "At speed" within 5% of the target |
| GECKO_POWER | 0.5 | Feed wheel power |
| OUTTAKE_POWER | 0.5 | Power when the intake reverses |
| TRIGGER_THRESHOLD | 0.1 | Trigger press needed to count as shooting |
| PARK_POWER / PARK_TIME_MS | 0.6 / 1000 | Autonomous drive values |

## Telemetry
Battery voltage, shooter velocity, shooter target, and an "at speed" flag.

## Build and deploy
Open the project in Android Studio, connect to the Control Hub, then select an OpMode on the Driver Station.

## Status
In progress: learning the Limelight camera for a turret shooter. Planned: encoder-based autonomous.

## Credits
Code by Nishad Kulkarni. Built on the FTC SDK (see its license). Robot hardware built by the team.
