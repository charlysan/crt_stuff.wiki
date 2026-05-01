## Sony PVM-1351Q Screen Issue

Sony PVM-1351Q exhibiting a washed-out over-bright picture — diagnosis and repair notes

*Root cause: a degraded resistor in the neck board causing excessive G2 voltage.*

### Observed Symptoms

- Visible retrace lines
- Blacks look washed and "blueish"

<p align="center">
	<img width="70%" src="./img/sony_pvm_1351q/color_bars_screen_issue.jpg">
  <br>
  <small>"washed-out" image</small>
</p>

**Settings**:
* Brightness: min.
* Contrast: min.
* Screen (neck pot): min.

**Input Signal**:
- RGBS with color bars


### Visual Inspection

#### Neck Board (C Board) 
- No visible cold solder joints in Neck Board

#### PSU Board (G Board)

<p align="center">
	<img width="70%" src="./img/sony_pvm_1351q/g_board.jpg">
  <br>
  <small>G Board</small>
</p>

- Several cold solder joints
   * IC601
   * IC602
   * C631
   * C620

<p align="center">
	<img width="70%" src="./img/sony_pvm_1351q/cold_solder_joints.jpg">
  <br>
  <small>Cold solder joints</small>
</p>

   

- 1000uF ELNA Capacitors look slightly bulded
   * C625
   * C627
   * C629

<p align="center">
	<img width="70%" src="./img/sony_pvm_1351q/c627_elna.jpg">
  <br>
  <small>Bulging caps in PSU Board</small>
</p>

ESR measurements (using Fnirsi LCR-P1)

```
C625:
vloss: 7.4%
esr: 0.18 Ohms
cap: 835 uF

C627:
vloss: 1.7
esr: 0.11
cap: 1000uF

C629:
vloss: 0.8
esr: 0.14
cap: 976uF
```

### Voltage Measurements

#### G Board Voltages
DC Voltage measurements in G Board showed the following values:

(Measured in CN605 and CN606 with tube connected and showing 4 color bars.)


```
15v  -> 16.5    OK
115v -> 115v    OK
5v a -> 4.8v    OK
5v b -> 5v      OK
-15  -> -19.9v  High
7v   -> 10v     High
```

**Note**:
`7v` and `-15v` rails are not loaded. You can see in A board schematics (p74) that those lines go straight to `CN304`, which is not populated. This connector was used to power `BKM-101C — Component SDI Kit`. That being said, it is expected to get higher values as there is no load connected to them.

<p align="center">
	<img width="70%" src="./img/sony_pvm_1351q/cn304.jpg">
  <br>
  <small>7v and -15v rails are not loaded</small>
</p>

#### C Board Voltages

(Measured with tube connected and showing 4 color bars.)


```
180v -> 182.5v
G2   -> 637v
```

**IMPORTANT NOTE**: 
While measuring `G2` in neck board, I noticed that the screen issue disappeared. As soon as I touch G2 with the multimeter probe, the "blueish" goes away. This was a key clue, as it means that the issue must be related to some impedance problem in G2 circuit (The multimeter's impedance applied between G2 and ground somehow corrects the issue). 
A quick check on the resistors near G2 showed the culprit:

**R722**

<p align="center">
	<img width="70%" src="./img/sony_pvm_1351q/c_board.jpg">
  <br>
  <small>G2 circuit in Neck Board</small>
</p>


<p align="center">
	<img width="70%" src="./img/sony_pvm_1351q/r722.jpg">
  <br>
  <small>R722</small>
</p>


This resistor measured ~4 MOhms, instead of the expected `680K`.


### Fix

- I first replaced the bad caps in G board, and reflowed all cold solder joints. However, even though this is critical, it didn't fix or affect the image in any way.
- After replacing `R722` in neck board, the screen issue was gone.
   * `G2 = 370V` (with screen pot at min.) vs `647V` with faulty resistor. Expected nominal G2 voltage is ~366V-888V (See Service Manual - page 83)


<p align="center">
	<img width="70%" src="./img/sony_pvm_1351q/cvsm2.jpg">
  <br>
  <small>Screen after R722 replacement</small>
</p>

### References

- [Sony PVM-1351Q Service Manual](https://github.com/charlysan/crt_stuff/blob/main/docs/PVM-1351Q_Service_Manual.pdf)
- [Shmups Forum Discussion](https://shmups.system11.org/viewtopic.php?p=1596538)
