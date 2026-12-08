# Tuchka

A small cloud that keeps your passwords and types them into the browser in one click. For Windows 10 and 11.

**[Download Tuchka.zip](https://github.com/moskva1988/tuchka-app/releases/latest/download/Tuchka.zip)** · [the page of the program](https://moskva1988.github.io/tuchka-app/)

1. Download `Tuchka.zip` and unpack it (right-click → **Extract All…** → **Extract**). Inside are `Tuchka.exe` and `How to start Tuchka.pdf`; there is nothing to install.
2. Right-click `Tuchka.exe` → **Properties** → at the bottom of the **General** tab tick **Unblock** → **OK**, then start it. (No Unblock line? Then the file is not blocked: just start it.)
3. Create a master password. Tuchka saves a recovery letter with a code in `Documents\Tuchka`: with it you can set a new master password if you forget yours. Move this letter to a safe place.
4. Import the passwords from the CSV file of your browser, or add them by hand.
5. On a login page click the floating cloud or press Ctrl+Alt+P.

Free for private persons; organisations need a license — see [LICENSE.txt](LICENSE.txt).

The passwords stay on your computer, in one encrypted file, `Documents\Tuchka\Tuchka.dat`. Nothing is sent anywhere.
To move to another computer, take this file with you, or use **Export account** and **Import account** in the ☰ menu.

If you start it without unblocking, Windows may show a blue window "Windows protected your PC": click **More info**, then **Run anyway**. Where there is no Run anyway button (often on work computers), press **Don't run** and unblock the file as in step 2. Tuchka is a small free program without a paid publisher certificate, so Windows does not know it yet and asks once.

The bare program is still at https://github.com/moskva1988/tuchka-app/releases/latest/download/Tuchka.exe .
