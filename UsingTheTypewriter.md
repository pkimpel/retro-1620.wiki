## Using the Typewriter

The typewriter device used with the 1620 was a modified IBM 731 Selectric. It printed at a maximum rate of 15.5 characters/second and had a maximum carriage width of 85 columns. The typewriter could not be used off line. Unless the 1620 issued a read command to the typewriter, they keyboard was locked. The SPACE, TAB, and RETURN keys, however, could always be used locally to reposition the typeball and advance the paper.

The retro-1620 emulator attempts to reproduce the functionality of the typewriter and the appearance of its output. In the emulator, the typewriter has its own window and looks like this:

![retro-1620 Typewriter](images/Typewriter-Window.png)

The window can be moved to any position on the screen and resized both horizontally and vertically. The window can be minimized, but closing the window will render the typewriter unusable until the emulator is restarted.

Whenever the typewriter is selected for either input or output, the **TWPR SELECTED** lamp on the Control Panel will be lit. This lamp will go out when the input or output operation to the typewriter terminates.


## Output to the Typewriter

The large white area of the window represents the "paper" in the typewriter. It will grow or shrink in response to the window being resized, and will scroll once the amount of output vertically exceeds the visible paper area. The maximum capacity of the paper is 10,000 lines -- approximately ten hours of printing. When the amount of scrolled output exceeds this limit, the oldest lines in the scroll buffer will be discarded.

Flag bits are printed as a bar over the flagged digit. Flag bits are recognized only in numeric output -- the Dump Numerically (DN, 35) and Write Numerically (WN, 38) instructions.

Output to the typewriter for Write Numerically (WN, 38) and Write Alphanumerically (WA, 39) instructions is terminated when a "Record Mark-like" character is encountered in memory. This terminating character is not printed. A "Record Mark-like" character is one having its 8 and 2 bits set, which includes the Record Mark (hex A), Group Mark (hex F), and the hexadecimal digit values B and E. For alphanumeric output, this terminating code is recognized only in the "numeric" digit of the character's digit pair, i.e., the digit at the odd address.

Below the paper area are text boxes to configure the typewriter. Those on the bottom-left set margins:

  * The value in the **Margin Left** box determines the number of positions by which typing is indented on the left.
  * The value in the **Right** box determines the last printing position on the line. Attempting to print beyond the right margin causes an automatic carriage-return.
  * The left margin must be less than the right margin and not less than zero.
  * The right margin must be 85 or less.
  * The difference between the right and left margins is the maximum number of characters that can be printed on a line.

The **Tab Stops** box on the bottom-right contains a comma-delimited list of 1-relative tab stops, i.e., a tab stop set at 9 will have eight print positions to the left of it; a stop at 57 will have 56 print positions to the left of it.

  * By default, tab stops are set at every eight positions.
  * The list of tab stops must be specified in ascending order and must be separated by commas.
  * The commas may be surrounded by spaces. Empty fields between commas are ignored.

To change any of these configuration settings, simply click in or tab into one of the boxes and change the text. Clicking or tabbing out of the box will set that value. These settings are preserved across browser restarts.

The IBM Selectric logo at the bottom center of the window can be used to print the contents of the paper area, as discussed below under "[Capturing Typewriter Output](#capturing-typewriter-output)."


## Input from the Typewriter

When the typewriter is enabled for input, you use your workstation keyboard to enter the data. In order for your keystrokes to be sent to the typewriter, however, its window must have "the focus," i.e., it must be the currently selected window on the screen. If some other emulator window has the focus, the keystrokes will be sent to it, and probably ignored.

There are two ways that the typewriter can be enabled for input:

  1. The program running in the 1620 executes a Read Numerically (RN, 36) or Read Alphanumerically (RA, 37) instruction that selects the typewriter using device code 01.
  1. Pressing the **INSERT** button on the Control Panel. This button is effective only when the system is in the MANUAL mode. Pressing this button automatically sets up a Read Numerically instruction in the CPU, sets the IR-1 and OR-2 registers to zero, and places the system in AUTOMATIC mode. The values of numeric keystrokes are stored in memory starting at address zero, and the OR-2 register increments by one for each digit entered.

Input from the typewriter is terminated in one of three ways:

  1. By pressing the **RELEASE** button on the Control Panel. This disables the typewriter for input and places the system in the MANUAL mode. The **START** button on the Control Panel can be pressed to continue execution at the address currently in register IR-1.
  1. By pressing the **R/S** (Release/Start) key on the typewriter. This is equivalent to pressing the **RELEASE** followed by the **START** buttons on the Control Panel, except that the typewriter also prints a special symbol on the paper. In the emulator this special symbol is represented by `§`.
  1. If the typewriter has been enabled for input using the **INSERT** button, then after 100 digits have been entered and the final digit is stored at address 99. At that point, the typewriter behaves as if the **RELEASE** button had been pressed, and the system is placed in the MANUAL mode.

While the typewriter is enabled for input, the paper area will show a green border. A real typewriter made some mechanical noise when it was enabled, which confirmed to the operator that the typewriter was ready for input. The green border is the emulator's analog for that behavior. This border disappears when the release occurs.

As keystrokes are sent to the typewriter window, the system will process them. If the keystrokes are valid for typewriter input, they will be echoed to the paper. Invalid keystrokes will cause the cursor on the paper (`_`) to flash momentarily.

The following keys are valid for input when the typewriter is enabled for numeric input:

  * Digits `0`-`9`
  * Space, which is stored as a `0`
  * `@` which is stored as the numeric-blank code, hexadecimal `C`
  * `` ` `` or `~` which represent the **FLG** key on the typewriter. This echoes as an over-line. The next digit entered will be echoed under the over-line to indicated it is flagged, and the digit will be stored in memory with its flag bit set.
  * Backspace, which represents the **CORR** key on the typewriter. This echoes as a mid-line bar on the paper. The memory address in OR-1 where the next digit will be stored is decremented by one for each press of this key.
  * `|` which represents the Record Mark key on the typewriter. This echoes as &#x2021; and is stored in memory as hexadecimal `A`. It is typically used to mark the end of the input in memory.
  * `#` which represents the **R/S** key discussed above. This echoes as `§`

The following keys are valid for input when the typewriter is enabled for alphanumeric input:

  * Letters `A`-`Z`, digits `0`-`9`, and the space. Lower-case letters may be entered and are converted to upper-case.
  * Special characters `.`, `,`, `$`, `@`, `+`, `-`, `*`, `/`, `=`, `(`, `)`
  * The `` ` `` and `~` keys that indicate a flag are ignored.
  * Backspace, the **CORR** key, which echoes as a mid-line bar. The memory address in OR-1 where the next digit will be stored is decremented by two for each press of this key.
  * `|` which represents the Record Mark key and echoes as
  * `#` which represents the **R/S** key and echoes as `§`

Note that for both numeric and alphanumeric typewriter input, no Record Mark is stored in memory automatically. You must use the `|` key to enter one into memory if needed.


## Capturing Typewriter Output

There are two ways to capture the output from the typewriter paper area and preserve it after the emulator is powered off.

First, clicking the IBM Selectric logo in the bottom-center of the typewriter window will display the browser's standard print dialog box. You can use this to print all or part of the contents of the paper area using a printer driver on your local workstation. The paper area will remain undisturbed.

Second, you can extract the contents of the paper area as ASCII text by double-clicking anywhere in the paper area. This will open a temporary window, convert the characters on the paper to plain ASCII glyphs, and place the converted text in the temporary window. It will then discard the entire contents of the paper area, leaving it blank.

From the temporary window you can save the contents of the window to a file, print it, or copy/paste the data into another program. If you do a save on the window, make sure you save as _text_, not HTML. When you are finished, simply close the temporary window.

The character glyphs in the paper area are converted to plain ASCII glyphs as follows. These conventions are based on those used by the Computer History Museum IBM 1620 Jr. project:

  * Record Mark (&#x2021;) is converted to `|`
  * Group Mark (&#x2262;) is converted to `}`
  * The character representing the R/S key (§) is converted to `#`
  * Flagged `0` is converted to `]`
  * Flagged `1`-`9` are converted to lower-case `j` through `r`, respectively.
  * Flagged numeric blank is converted to `~`
  * Flagged Record Mark is converted to `!`
  * Flagged Group Mark is converted to `"`
  * All "pillows" (&#x25AE;) for invalid digit and character codes, flagged or not, are converted to `?`
  * All other characters are extracted without change.

If you simply want to clear the paper area, double click the paper and then just close the temporary window.
