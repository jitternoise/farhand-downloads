# Farhand

Control one of your computers from another, across different networks. Everything is encrypted
from one computer to the other, and you need no account.

## Download version 0.6.1

Install Farhand on both computers. Choose the file for each one:

| System | Download | After opening it |
| --- | --- | --- |
| Windows | [Farhand-Setup-0.6.1.exe](https://github.com/jitternoise/farhand-downloads/releases/download/v0.6.1/Farhand-Setup-0.6.1.exe) | Farhand installs itself and opens |
| Ubuntu, Debian, Mint | [Farhand-0.6.1.deb](https://github.com/jitternoise/farhand-downloads/releases/download/v0.6.1/Farhand-0.6.1.deb) | Choose **Install** and enter your password |
| Fedora, openSUSE | [Farhand-0.6.1.rpm](https://github.com/jitternoise/farhand-downloads/releases/download/v0.6.1/Farhand-0.6.1.rpm) | Choose **Install** and enter your password |
| Other Linux | [Farhand-0.6.1.AppImage](https://github.com/jitternoise/farhand-downloads/releases/download/v0.6.1/Farhand-0.6.1.AppImage) | See below |

There is no Mac version yet. These files are for PCs with an Intel or AMD processor.

**Windows** says that it protected your PC, because Farhand has no paid certificate. Choose
**More info**, then **Run anyway**. If Windows asks whether Farhand may use the network, choose
**Allow**. The Windows installer is new and hasn't been tried on a real computer yet.

**The AppImage** doesn't get installed. Right-click it, choose **Properties** and allow it to run
as a program, then double-click it.

## Connect

1. Open Farhand on both computers.
2. On the computer you want to control, choose **Get pairing code**.
3. On the other one, choose **Add computer**, type the code and pick a nickname.
4. Double-click the nickname to connect.

Only give a pairing code to someone you want to let control your computer. Farhand has to be
running on the computer you connect to. Control goes in one direction only.

If the computer being controlled runs Linux with Wayland, it asks two questions: turn on
**Allow Remote Interaction** in the first, and choose the screen to share in the second. The
second one comes back each time Farhand starts.

## Update or remove

To update, open the newer file in the same way. Your computers and settings stay. To remove
Farhand, use your system's list of programs. An AppImage can simply be deleted.
