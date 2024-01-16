# Using the 1627 Plotter

The IBM 1627 plotter came in two versions, Model 1 with an 11-inch carriage (actually a relabeled CALCOMP 565) and Model 2 with a 29.5-inch carriage (a relabeled CALCOMP 563). The emulator presently supports only the Model 1 version.

The window for the plotter in the emulator looks like this:

![1627 Plotter](images/Plotter-Window.png)

The Model 1 plotter drew in 0.01-inch steps and operated at 300 steps/second. It had a carriage that mounted the pen and a pin-feed drum that moved the paper on which a plot was drawn. Plotting was accomplished by moving the carriage back and forth in the horizontal direction (generally considered to be the Y-axis of the plot) while the drum rotated up and down under the pen in the vertical direction (the X-axis).

The plotter was a fairly dumb device. It simply moved the pen in one of eight directions relative to its current position &ndash; horizontally left and right, vertically up and down, or in either direction along the two diagonals. It had no internal coordinate system, and the 1620 had no idea where the pen was. Thus, the plotter typically required manual setup to position the pen so that it matched what the plotting software on the 1620 was expecting.

The plotter attached to the 1620 through the paper-tape punch channel. A system could have a plotter or a paper-tape punch, but not both at the same time. The plotter connected to the channel through the IBM 1626 control unit, which converted paper-tape codes coming from the 1620 into control signals for the plotter.

The 1620 sent commands to the plotter as single digits, 1-8 for stepping in a horizontal, vertical, or diagonal direction, 0 for pen down, and 9 for pen up. See the _[IBM 1627 Plotter](http://bitsavers.org/pdf/ibm/1130/A26-5710-0_1627_Plotter.pdf)_ manual for diagrams of the plotter and definitions of its commands.


## Plotter Configuration

The plotter is not part of the default system configuration, so you will need to add it by clicking the **Configure System** button on the emulator's home page.

The plotter has two configuration options:

**Scale** determines the width of the plotter window on the screen when the emulator initializes, either 50% of full size (the default) or 100%. This setting does not affect the scale at which the plot is drawn internally, which is always one pixel per 0.01-inch plotter step. It only affects the scale at which the image is displayed on the screen. This display scale can be changed dynamically by resizing the plotter window horizontally, as discussed in the next section.

The option for 50% scale is recommended for general use. Setting the scale to 100% percent results in a window that is almost 1200 pixels wide, which could be an issue on systems with small screens. Note that if the [Persistent Window Positions](ConfiguringTheEmulator#system-properties) option is enabled in the system configuration, that will override the scale setting, and the plotter window size and display scale will be restored to what they were the last time the emulator was used.

**Max Height** determines the maximum vertical size of the internal plotting area. The default is 4,096 pixels (about 3.4 feet or 104cm). It ranges from 2,048 pixels (20 inches or 52cm) to 32,767 pixels (27.3 feet or 832cm), presently the largest value that is supported across all of the popular browsers. The width of the internal plotting area is always 1,100 pixels (11.0 inches or 28cm).

Note that the value of this option has a significant impact on the amount of memory the browser must allocate for its internal drawing canvas &ndash; approximately the height in pixels times 4,400 bytes. Setting this option to one of the larger values may affect emulator performance and reduce the plotter's drawing speed, particularly with heights of 16,384 pixels or greater, but the effect varies by browser.


## Plot Size and Orientation

In the real plotter, the paper fed from a 120-foot roll in the upper-back of the unit, across the drum, and out the bottom. The other end of the paper was either wound around a take-up spool or fell loose below the plotter. Thus, as the plot was drawn, the paper moved downward and the area being plotted moved upward.

Alas, that orientation is opposite of the way that scrolling works for GUI windows, so in the emulator, the plotting area is rotated 180&deg;, as if the plotter had been turned upside down. Therefore, as the plot is drawn, the "paper" scrolls upward and the image being plotted moves downward in the window. The left-right orientation is also reversed, so that the stepping-command digits operate thus when viewed in the plotter window:

![Emulated Plotter Commands](images/Plotter-Motions.png)

In the internal coordinate system maintained by the emulator, the (0,0) coordinate is at the middle-right of the plotting area. This is the position in which the pen is placed when the system initializes or when the **HOME** or **CLEAR** buttons described below are clicked. The X-coordinate increases from top to bottom in the window and the Y-coordinate increases from right to left. Note that 1620 software is unaware of this coordinate system and its software may use a different convention.

The dashed red lines crossing over the plotting area show the current location of the pen. As the plot is drawn, the vertical line moves left and right, modeling the horizontal movement of the pen along its carriage. The plotting area scrolls vertically, modeling the up/down rotation of the drum under the pen. The horizontal line generally does not move, although resizing the plotter window so that it is taller may cause the line to move into the upper half of the window temporarily.

The plotter window can be resized at any time. Resizing the window vertically will change the height of the visible plotting area, but will not change the scale of the display. Resizing the window horizontally will change the scale of the plot's display proportionately. The internal image of the plot does not scale &ndash; resizing horizontally simply changes the magnification of the image.

Note that at 50% scale, one plotter step equates to one-half of a pixel on the screen. Most browsers will apply anti-aliasing techniques to improve the rendering of the image. That may cause portions of lines to appear in shades of gray or not at all. At exactly 50% scale, the anti-aliasing works well. Above 75%, the anti-aliasing done by most browsers does not have a significant effect on the visible image. The effect varies at other scale factors, but visible image defects become significant below 50%, where plotter steps equate to less than half a pixel.

Below a scale factor of about 18%, scaling is disabled, and resizing the window smaller will simply clip the visible portion of the plotting area. This affects neither the internal image being drawn nor the ability of the 1620 to continue drawing the image.

Scaling does not affect the **PRINT** or **SAVE** controls discussed in the next section &ndash; those always render the image at 100% scale, subject to any additional scaling the printer may do.


## Plotter Manual Controls

Along the right side of the plotter window are a set of manual control buttons and status annunciators.

**STEP** &ndash; Clicking an arrow button in this section moves the pen one 0.01-inch increment. Clicking the left/right buttons moves the pen carriage one step horizontally; clicking the up/down buttons moves the plotting area (i.e., the drum) under the pen one step vertically. Note that it is the plotting area that moves vertically, so clicking the down button moves the plotted image upward in the window, and vice versa.

**FAST** &ndash; Clicking an arrow button in this section moves the pen in the indicated direction at full speed as long as the button is held down. Use these buttons to achieve a coarse positioning of the pen, then use the **STEP** buttons for fine adjustments.

**(_hhh_,_vvv_)** &ndash; This annunciator between the **STEP** and **FAST** buttons shows the current pen position in the plotter's internal coordinate system. _hhh_ is the horizontal position of the carriage, ranging from 0 on the right to 1099 on the left. _vvv_ is the vertical plotting area position, ranging from 0 at the top of the area to the configured maximum pixel height at the bottom. The plotter will not position the pen outside of these limits. The annunciator is updated whenever the pen is moved either manually by the operator or programmatically from the 1620.

**PEN** &ndash; Clicking an arrow button in this section raises or lowers the pen in the plotting area, thus determining whether carriage motion draws a line or simply moves the pen. The annunciator below the buttons indicates the pen's current state. The state can be changed manually using the buttons or programmatically from the 1620.

**PRINT** &ndash; Clicking this button opens the browser's print dialog to enable printing the plotting area. The window borders, window title bar, manual controls area, and red cursor lines are not printed. The printed image will be centered horizontally on the page without any margin added, and include only that portion of the plotting area where drawing occurred.

If you require additional margin, that will need to be configured in your printer driver. Most printer drivers can also scale what is being printed, and that may affect the size of the printed plot.

Using this control while the plotter is operating is not recommended, as it will freeze the emulator as long as the browser's print dialog is open. The plotting area is not altered by printing.


**SAVE** &dash; Clicking this button converts the plotting area to a PNG image and opens a dialog box to save the file to your local system. The saved image will include only that portion of the plotting area where drawing occurred, plus a one-pixel blank border around the image.

Using this control while the plotter is operating is not recommended, as it will freeze the emulator as long as the browser's save dialog is open. The plotting area is not altered by saving the image.

**HOME** &ndash; Clicking this button positions the pen at the (0,0) position. The pen does not step to that position &ndash; it moves there instantly &ndash; something the real plotter could not do. Any image currently drawn in the plotting area is otherwise unaffected.

**CLEAR** &ndash; Clicking this button erases the entire plotting area and repositions the pen at the (0,0) position. The emulator raises an alert first to confirm that you want to do this. If the height of the plotter window has been changed, clicking this button will also relocate the (0,0) coordinate to the new vertical middle of the window.

Below the buttons are four colored bars, one each for black, red, green, and blue. Clicking one of these bars changes the pen color. A white dot below the bars indicates the currently-selected color. The color defaults to black when the emulator is initialized. Colors can be changed at any time, even while the plotter is operating. Erasing the plotting area with the **CLEAR** button does not affect the current pen color.

The 1627 was a monochrome device. Changing the pen color required stopping the plot, disassembling the pen holder on the carriage, replacing the pen cartridge, and then resuming the plot. Clicking the colored bars is simply a convenient analog to that operation. There was (and is) no way to programmatically change the color.

At the bottom of the panel the current scaling factor is displayed as a decimal fraction, i.e., 50% shows as 0.500 and 100% shows as 1.000. Depending on the size of your monitor, factors greater than one are possible. The factor will change as the window is resized horizontally.


## Plotter Software

You can control the plotter directly in machine language or SPS by writing numerically or alphanumerically to the paper-tape punch (unit 2), e.g., in SPS:
```
       WNPT BUF
BUF    DSC  19,022224444666688889@
```
You can also use `PUNCH TAPE` statements in FORTRAN, but this will likely not be very efficient in terms of either performance or memory utilization.

The retro-1620 project has found and restored three utility plotting routines written in SPS that can work together: `PLOT`, `CHAR`, and `POINT`. Listings of these were discovered in [a 1967 paper](https://www.kgs.ku.edu/Publications/Bulletins/CC/15/CompContr15.pdf) from the Kansas Geological Society. PLOT and CHAR appear to have been supplied by IBM as program number 1620-LM-042. Comments in the PLOT listing indicate that some modifications to the original IBM version had been made. The provenance of `POINT` is unknown.

These routines are designed to be called from FORTRAN II-D under Monitor I, although it is also possible to call them from SPS coding. The routines must be assembled and stored on disk prior to compiling a calling program. The source code for the routines is available as assembly decks in the [project repository](https://github.com/pkimpel/retro-1620/tree/main/software/plotter) and on the [project hosting site](https://www.phkimpel.us/IBM-1620/software/plotter/).

The following sections describe each routine.


### PLOT Subroutine

`PLOT` is a subroutine for simple plotting of data points and drawing straight lines. With it you can define a coordinate system that will scale the data points to fit within a plot of a specified size. Optionally, the routine can draw axes with tick points or a full grid with lines at specified intervals. The routine can also control the pen's up/down state and move the pen to coordinates in the scaled coordinate system.

PLOT considers the X-axis of the plot to be along the length of the plotting area and the Y-axis to be horizontal across the plotting area. The origin is at the intersection of the axis lines (if they are drawn), i.e., at the scaled position (XMIN, YMIN) discussed below. On the first call to PLOT in a program run, the origin will be at the current pen position. On subsequent calls, that origin will be retained unless you call `PLOT(8)`.

Drawing in PLOT's positive X-direction moves the pen down (and the plotting area up) as you are viewing the plotter window. Drawing in PLOT's positive Y-direction moves the pen to the right. Thus, the origin of the plot and the initial pen position will usually need to be towards the left side of the plotter window, and you may need to position the pen manually before a program begins to draw.

You call PLOT in FORTRAN as follows:
```
    CALL PLOT(IC, list)
```
where `IC` is an integer expression and _list_ is an optional list of floating-point expressions. The use of _list_ and the number of values it must contain  depend upon the value of `IC`:

**`IC = 1, 101, 201`** are initialization and configuration calls. All take a _list_ of the form XMIN, XMAX, XL, XD, YMIN, YMAX, YL, YD, where:

  * XMIN, YMIN are the minimum values to be plotted on the respective axes.
  * XMAX, YMAX are the maximum values to be plotted on the respective axes.
  * XL, YL are the lengths of the respective axes in inches.
  * XD, YD are the intervals in scaled units for tick marks or grid lines on the axes. For example, if XMIN=0.0, XMAX=15.0, and XD=1.0, the routine will place 15 ticks or grid lines along the X-axis at positions corresponding to the values 1.0, 2.0, 3.0, ... 14.0, 15.0.

The value of `IC` controls the type of axes that are drawn:

  * **`IC=1`** &ndash; X and Y axes will be drawn and marked with ticks at the XD and YD intervals.
  * **`IC=101`** &ndash; Axes and a full grid will be drawn with grid lines at the XD and YD intervals.
  * **`IC=201`** &ndash; The routine will calculate its internal scaling according to XMIN, XMAX, XL, YMIN, YMAX, and YL, but no axes will be drawn. XD and YD must be present, but are not used.

**`IC = 0, 9, 90, 98`** &ndash; are pen movement and drawing calls. Each has a _list_ with exactly two expressions defining (X,Y) coordinates in scaled units. The values of these expressions should be within the specified min/max range. PLOT does not constrain drawing within that min/max range, however. The routine will translate its coordinate values to the appropriate 0.01-inch stepping commands, thus:

  * **`IC=0`** &ndash; Move to (X,Y) with the pen in its current state, draw a small `+`, and leave the pen down.
  * **`IC=9`** &ndash; Move to (X,Y) with the pen in its current state, draw a small `+`, and raise the pen.
  * **`IC=90`** &ndash; Move to (X,Y) with the pen in its current state and lower the pen. No marker at the destination point is drawn.
  * **`IC=98`** &ndash; Raise the pen, move to (X,Y), and leave the pen up.

The remaining calls have an empty _list_:

  * **`IC=7`** &ndash; Raise the pen, move to position (XMAX + 2.5 inches, YMIN) and leave the pen up. This can be used to position the pen for a new plot with the Y axis at the same offset and the X axis 2.5 inches below the plot just completed.
  * **`IC=8`** &ndash; Reinitialize PLOT's coordinate system at the current location of the pen, i.e., assume the current pen position is now (XMIN, YMIN).
  * **`IC=99`** &ndash; Raise the pen; no movement takes place.

You can view and download [this FORTRAN compile deck](https://www.phkimpel.us/IBM-1620/software/plotter/Plot-Demo-1.card) for a program that demonstrates the use of `PLOT`. A second demo [can be found here](https://www.phkimpel.us/IBM-1620/software/plotter/Plot-Demo-2.card).


### CHAR Subroutine

`CHAR` draws a character string that is created by a FORTRAN `FORMAT` specification. The origin of each character is at its lower-left corner when viewing the character upright, e.g., the bottom of the left leg of an "A". The first character is drawn starting at the current pen position. The plotter will not draw above its (0,0) origin, so when drawing text horizontally (see **orientation** below), make sure there is sufficient space above the starting pen position for the characters to fit. After the string is drawn, the pen is raised and returns to its original position, where it remains raised. The FORTRAN calling sequence is:
```
        CALL CHAR(items, size, orientation, values...)
    nnn FORMAT(...)
```
where:

  * **items** &ndash; is an integer expression specifying the number of items in the variable-length value list. This number does not include the first three parameters, so if you simply need to write a literal text string with an H format and not include any expressions in the list, this parameter should be specified as zero.
  * **size** &ndash; is a floating-point expression specifying the size of the characters in inches. The characters are drawn centered within a square area of this width and height.
  * **orientation** &ndash; is an integer expression specifying the orientation of the text. If the value is zero, the text is drawn parallel to the X-axis (i.e., vertically along the height of the plotting area &ndash; down on the window), otherwise it is drawn parallel to the Y-axis (horizontally across the window).
  * **values...** &ndash; is a list of zero or more expressions as they would be specified in a FORTRAN `PRINT` or `PUNCH` statement, except that no iteration of array indexes is supported. The number of items in this list _must_ match the value of the **items** parameter, _otherwise the routine will not return to the correct address in the caller_. These expressions will be formatted according to their corresponding specifications in the `FORMAT` declaration.
  * **nnn** &ndash; is a statement label for the `FORMAT` declaration, which must immediately follow the `CALL CHAR` statement. This label is not used by CHAR, but is required by the FORTRAN compiler. Presumably some other formatted I/O statement could reference the label as well.

The characters supported by CHAR are:

![CHAR Glyphs](images/CHAR-Symbols.png)

This string was drawn by the following FORTRAN code:
```
          CALL CHAR(2, 0.25, 1, X, Y)
      901 FORMAT(49HABCDEFGHIJKLMNOPQRSTUVWXYZ .)+$*-/,(=@ 0123456789)
```
Note that `$` is drawn as a barred-L (presumably for Pounds Sterling) and `@` is drawn as <code>&plusmn;</code>.

The routine does not support the `FORMAT` "/" specification or the implicit new-line that occurs if you exhaust the `FORMAT` specifications when items remain in the list. A "/" clears the format buffer without plotting anything that was formatted before it. Running off the end of the `FORMAT` causes the routine to exit, ignoring any remaining items in the list.

You can view and download [this FORTRAN compile deck](https://www.phkimpel.us/IBM-1620/software/plotter/Char-Demo-1.card) for a program that demonstrates the use of `CHAR` and which generated the sample above.


### POINT Subroutine

`POINT` draws a symbol centered on the current pen position. After the symbol is drawn, the pen is raised and returns to its original position, leaving the pen raised. The FORTRAN calling sequence is:
```
    CALL POINT(style, size, times, no-dot)
```
where:

  * **style** &ndash; is an integer expression interpreted as a four-digit positive value of the form _aabb_. _bb_ must be a value in the range 1 to 10 that specifies the symbol to be drawn. If _aa_ is not zero, it must also be a value in the range 1 to 10, and specifies a second symbol that is to be drawn on top of the first one.
  * **size** &ndash; is a floating-point expression specifying the size of the symbol(s) in inches. Each symbol is drawn within a square area of this width and height.
  * **times** &ndash; is an integer expression in the range 1 to 5 that specifies the number of times the symbol is to be drawn. Values higher than 1 cause the symbol to be redrawn over itself that number of times.
  * **no-dot** &ndash; is an integer expression that specifies whether a small dot is to be drawn at the origin (center) of the symbol. If the low-order digit of this value is zero, a dot is drawn, otherwise no dot is drawn. Higher-order digits in the value are ignored.

The symbols available in POINT are shown below, left-to-right from 1 to 10, each with a center dot. These were drawn with a size of 0.3333333 inch on 0.5-inch centers:

![POINT Symbols](images/POINT-Symbols.png)

You can view and download [this FORTRAN compile deck](https://www.phkimpel.us/IBM-1620/software/plotter/Point-Demo-1.card) for a program that demonstrates the use of POINT.


### Using POINT and CHAR with the PLOT Routine

The `POINT` and `CHAR` routines do not use a coordinate system. They simply draw whatever they're told to at the current pen position and return to that position when they are done. You can use `PLOT` to position the pen before calling the other two, whether you are going to use it to plot other points or not. The CHAR and POINT demonstration programs show examples of this.

Note that if the first parameter to a PLOT initialization call is 201, it will set up the scaling for a coordinate system without drawing any axes. In that mode, you can use PLOT simply to move the pen around.


### Programmatically Setting the Plot Origin

You can take advantage of the fact that `PLOT` does not constrain pen movement to the (XMIN, YMIN), (XMAX, YMAX) boundaries specified in its setup calls, plus the fact that the plotter will not position the pen outside of its physical plotting area, to position the pen to a known location on the plotting area. This is useful for positioning the pen to a predetermined point programmatically instead of using the plotter's manual controls.

The technique is illustrated by this example, which will position the pen 2.5 inches from the left margin and 1.0 inch down from the pen's original position:
```
    C                   XMIN  XMAX  XL    XD   YMIN   YMAX   YL     YD
          CALL PLOT(201, 0.0,100.0,1.0,100.0,   0.0,1100.0,11.0,1100.0)
          CALL PLOT(98, 0.0, 1100.0)
          CALL PLOT(98, 100.0, 250.0)
          CALL PLOT(8)
```
The `PLOT(201,...)` call sets up a coordinate system one inch high by 11 inches wide with 100 coordinate units per inch, thus matching the plotter's physical width and step size, i.e., one PLOT unit equals one physical plotter step. PLOT now considers the (XMIN, YMIN) origin of this coordinate system to be at the current pen position.

The `PLOT(98, 0.0, 1100.0)` call then moves the pen 1100 units to the right. Since the physical plotting area is 11/0.01=1100 steps wide and the plotter will not move the pen beyond the right margin, this guarantees that, regardless of where the pen was originally, it will be end up at the right margin of the plotting area.

The `PLOT(98, 100.0, 250.0)` call then moves the pen to X=100, Y=250, which is 100 steps (one inch) down and 1100-250=850 steps to the left, leaving the pen 2.5 inches from the left margin.

The `PLOT(8)` call then resets PLOT's internal origin to be at the current pen position so that later calls will be relative to that position.

This example is written with the assumption that it will be the first use of PLOT in a program, and thus PLOT's origin will be that of the current pen location. If this will not be the first use of PLOT in the program, you may need to precede these calls by a `PLOT(8)` call to reset PLOT's internal origin.
