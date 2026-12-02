# 🧱 Course 1: Technical Support Fundamentals

> The building blocks of IT: computing history, hardware, operating systems, and structured troubleshooting.

## 🕰️ Computing: From Ideas to Hardware

- **Early computing:** Charles Babbage designed a general-purpose mechanical computer. Ada Lovelace wrote what is often described as the first computer program.
- **Hardware generations:** Vacuum tubes gave way to transistors, then integrated circuits and microprocessors. Each step made computers smaller, more reliable, and more affordable.
- **Moore's Law:** A historical observation about the growth in transistor density on integrated circuits. It is a useful way to describe past progress, not a guarantee that performance will double on a fixed schedule.
- **Binary and logic:** Computers represent data with bits (`0` and `1`). Logic gates such as **AND**, **OR**, and **NOT** combine those bits to perform operations.

## 🖥️ Hardware: What Each Part Does

| Component | Main job | Useful clue when troubleshooting |
| --- | --- | --- |
| **CPU** | Executes instructions and performs calculations. | A sustained high CPU load can make applications feel slow. |
| **RAM** | Holds data and programs currently in use; it is volatile. | Too little available memory can cause slowdowns when many apps are open. |
| **Motherboard** | Connects components and lets them communicate. | POST lights or beep codes can point to a component or connection issue. |
| **Storage** | Keeps files and software when power is off. HDDs use spinning disks; SSDs use flash memory. | A failing or full drive can prevent startup or saving files. |
| **Power supply (PSU)** | Converts wall power into the voltages the computer needs. | No lights or fans may indicate a power or connection issue. |

### 💿 Firmware, Operating Systems, and Interfaces

The startup path can be summarized as:

```mermaid
flowchart LR
    P[Power on] --> F[Firmware: BIOS or UEFI]
    F --> B[Bootloader]
    B --> K[Operating-system kernel]
    K --> S[Services and sign-in]
```

- **BIOS/UEFI:** Firmware that initializes hardware and starts the boot process. UEFI is the newer firmware interface.
- **Kernel:** The core of an operating system; it manages hardware, memory, and running processes.
- **Filesystems:** Windows commonly uses NTFS; Linux commonly uses ext4 or Btrfs; macOS commonly uses APFS.
- **GUI vs. CLI:** A graphical interface uses windows and menus. A command-line interface accepts typed commands and can make repeatable tasks easier to document.

## 🛠️ Professional Troubleshooting: Six Steps

1. **Identify the problem:** Ask what changed, who is affected, and when it started. Record the exact symptoms.
2. **Establish a theory:** Choose the most likely cause based on the evidence.
3. **Test the theory:** Run a low-risk check that can confirm or rule it out.
4. **Plan and implement a fix:** Make one controlled change at a time.
5. **Verify functionality:** Confirm the original issue is resolved and check for side effects.
6. **Document the outcome:** Record the cause, fix, and useful follow-up details.

```mermaid
flowchart LR
    I[Identify] --> T[Form a theory]
    T --> X[Test]
    X --> F[Fix]
    F --> V[Verify]
    V --> D[Document]
    V -. issue remains .-> T
```

> [!TIP]
> Change one thing at a time. If several settings change together, it becomes harder to tell which change solved the issue.

### 🧪 Suggested Practice: A PC Powers On but Shows No Display

Write down the symptoms, then work from low-risk checks toward component checks: verify monitor power and input, inspect the display cable, note any POST lights or beep codes, and document what each check tells you. Do not open a power supply; it can retain dangerous voltage.

## 📝 My Hardware Perspective

- **PC Building:** Since I've built my own systems, I find the hardware section the most intuitive. Knowing how a CPU and RAM physically interact makes it much easier to troubleshoot a "No POST" (Power On Self Test) issue.
- **Logic Gates:** It’s wild to think that complex games and software are just millions of tiny switches (Logic Gates) flipping on and off.
- **Empathy in Support:** I learned early on that when someone's computer breaks, they are usually frustrated. Staying calm and actually listening is just as important as knowing the technical fix.

## ✅ Key Takeaways

- Identify the failing layer before changing settings or replacing parts.
- Test a likely cause with a low-risk check, then verify the fix.
- Clear notes and calm communication are part of solving the technical problem.
