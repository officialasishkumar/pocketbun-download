<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/lockup-tagline-on-dark.png" />
    <img src="brand/lockup-tagline.png" alt="Pocketbun: little friends for your desktop" width="430" />
  </picture>
</p>

# Pocketbun for Windows

Little friends for your desktop: tiny 3D pals and pets that keep you company, dance when your
music plays, and remind you to drink water, stretch and get some sleep.

**[Download Pocketbun for Windows](https://github.com/officialasishkumar/pocketbun-download/releases/latest/download/Pocketbun-Setup.exe)**
(Windows 10 and 11, free)

You can try it in your browser first: **https://pocketbun.vercel.app**

## Installing

1. Run `Pocketbun-Setup.exe`.
2. If Windows shows a blue "Windows protected your PC" box, click **More info**, then
   **Run anyway**. Windows shows that for apps it hasn't seen much yet, and Pocketbun is new.
3. A short welcome asks your name, then helps you pick a pal and a pet.

Pocketbun needs no account and works without the internet. Everything you set up stays on your
computer.

## Checking your download

Each release comes with a `.sha256` file. To compare, run this in PowerShell and match the result
with the text in that file:

```powershell
Get-FileHash .\Pocketbun-Setup.exe -Algorithm SHA256
```

This repository only holds the installers (and the logo above). The Mac version is on its way.
