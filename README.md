# fedora-replicate

**Got a new computer? Make it feel like your old one.**

This free tool saves how your Fedora computer is set up, then sets up another
Fedora computer the same way: your apps, wallpaper, theme, keyboard shortcuts
and settings.

You don't need to be a computer expert. You will copy and paste a few
commands, and each one is explained.

> [!IMPORTANT]
> **This does not copy your personal files or passwords.** Copy your documents,
> photos, videos and downloads to a USB drive or cloud storage yourself.

## Before you start

You need:

- **Fedora Workstation 41 or newer** on both computers. To check, open
  **Settings → System → About**.
- **A free GitHub account.** This is where your saved setup is kept, in a
  private space only you can see. [Sign up here](https://github.com/signup).
- **An internet connection.**

**New to the terminal?** It's an app where you type commands instead of
clicking buttons.

- **Open it:** press the **Super** (Windows) key, type `terminal`, press **Enter**.
- **Paste into it:** press **Ctrl + Shift + V**, then **Enter**.
- **Typing your password:** nothing appears on screen as you type. That's
  normal. Type it and press **Enter**.

Paste one box at a time, and wait for each to finish before the next.

## Part 1: Save your old computer

This part doesn't change your apps or settings. It only makes a copy of them.

**1. Install two small helper programs.**

```bash
sudo dnf install -y git gh
```

**2. Sign in to GitHub.**

```bash
gh auth login --hostname github.com --git-protocol https --web
```

If it asks a yes/no question, press **Enter**. It then shows a short code.
Copy it, press **Enter**, and paste the code into the web page that opens.

**3. Tell git who you are.** Put your own name and email between the quotes.

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

**4. Download this tool.**

```bash
git clone --origin upstream https://github.com/ibmbt/fedora-replicate.git ~/my-fedora
```

**5. Create your private space on GitHub.**

```bash
cd ~/my-fedora
gh repo create my-fedora --private --source . --remote origin
```

**6. Save your setup.**

```bash
./update.sh --push
```

✅ **It worked if you see** `Committed and pushed to origin.`

To double-check, open your saved setup in the browser:

```bash
gh repo view my-fedora --web
```

You should see **my-fedora**, marked **Private**. Keep it private, because it
contains details about you and your computer.

> [!WARNING]
> **Erasing or giving away your old computer?** First make sure you see
> **my-fedora** on GitHub and have copied your personal files somewhere safe.

## Part 2: Set up your new computer

Install Fedora Workstation and log in as usual. Then open the terminal.

**1. Install the helper programs.**

```bash
sudo dnf install -y git gh
```

**2. Sign in to the same GitHub account.**

```bash
gh auth login --hostname github.com --git-protocol https --web
```

**3. Download your saved setup.**

```bash
gh repo clone my-fedora ~/my-fedora
```

**4. Start the setup.**

```bash
cd ~/my-fedora
./setup.sh
```

Enter your computer password when asked. Your apps are being downloaded, so
this can take a while. Lots of text will scroll past, and that's normal.

**5. Restart your computer.**

✅ **You're done!** Your apps and settings should be there. You'll still need to
sign in to your apps and websites again. A few apps may need installing by hand,
such as ones you originally downloaded from a website.

## Changed something later?

If you install a new app or change a setting, save again on that computer:

```bash
cd ~/my-fedora
./update.sh --push
```

## Something went wrong?

**Don't panic.** You can safely run the same command again, and it carries on
with whatever is missing.

| What you see | What to do |
|---|---|
| `Finished with failures` | Check your internet, then run `./setup.sh` again. |
| `No such file or directory` | Run `cd ~/my-fedora` first, then try again. |
| `Commit or push failed` | Repeat steps 2 and 3 of Part 1. Then run `git add -A`, `git commit -m "save"` and `git push -u origin HEAD`. |
| `Only Fedora is supported` | This tool can't be used on this computer. It only works on Fedora. |
| `Install these local RPMs by hand` | You installed these apps from a downloaded file. Download them again from their websites. |
| Settings or extensions look the same | Restart your computer. |

Still stuck? [Ask for help here](https://github.com/ibmbt/fedora-replicate/issues/new).
Describe what you were doing and paste the message you saw, but remove
anything private first. No question is too basic.

## Common questions

**Will it delete my files?**
No personal files are deleted. If it needs to replace a settings file, it keeps
the old one next to it, with `.bak-dotfiles` added to the name.

**Will it change the new computer's settings?**
Yes, that's its job. It also installs Fedora updates. It's best used on a
freshly installed computer, because desktop settings you've already changed
there, such as the theme and shortcuts, are replaced.

**Can other people see my setup?**
Not while **my-fedora** is private, unless you invite them.

**Does it work on Windows, Mac or Ubuntu?**
No, only on Fedora Workstation. Silverblue, Kinoite and Bazzite don't work either.

## Want more control?

The [advanced guide](docs/ADVANCED.md) covers everything that is saved, how to
choose what to include, how it works, and how to contribute.

Free to use under the [MIT License](LICENSE).
