# NillyTask Pro — Ultra-Light Native Windows 10/11 Task Manager & Performance Monitor

> **Πανάλαφρος (`~182 KiB`!), 100% Native Win32 Task Manager, Live Performance Monitor, Startup Manager & Old-Laptop RAM Rescue για Windows 10/11!**
> **Ανοίγει σε `<0.05s` ακόμα και όταν το CPU είναι στο `100%` — χωρίς το βαρύ WinUI/XAML του Windows 11 Task Manager (`~120 MB RAM`) και με `0 MB` background RAM όταν κλείσει!**
>
> **created by [Nilly graphics (Nillygraphics · Sotiris Christos)](https://nillygraphics.com/)**

---

## 1.4.0

Δες διεργασίες, γραφήματα CPU και RAM, εφαρμογές εκκίνησης και υπηρεσίες χωρίς λογαριασμό. Αν συνδεθείς, το θέμα, η ταξινόμηση και η τελευταία καρτέλα αποθηκεύονται στο δικό σου τοπικό προφίλ. Οι αλλαγές στο σύστημα εξαρτώνται από τα δικαιώματα των Windows.

Monitor processes, CPU, memory, startup apps and services as a guest. Sign in with Nilly Graphics to save your theme, sort order and last tab on this PC. Windows permissions apply to system changes.

## Σύγκριση

| Task Manager | Μέγεθος | RAM όταν τρέχει | Background RAM | Άνοιγμα σε παλιό Laptop | Ανάσα RAM & Debloat | Τιμή |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Windows 11 Task Manager (WinUI/XAML) | System App | ~90–140 MB | — | Αργό (κολλάει στο 100% CPU) | Όχι | — |
| **NillyTask Pro** | **~182 KiB** | **~16–24 MB** | **0 MB** | **<0.05s (Native Win32)** | **Ναι (1-κλικ Trim & Rescue)** | **0€ (MIT)** |

---

## Κύριες Δυνατότητες

1. **⚡ Διεργασίες σε Πραγματικό Χρόνο (0% WMI overhead):**
   - Ζωντανή μέτρηση **CPU %** (`GetSystemTimes`), **RAM (MB)**, Νήματα, Προτεραιότητα & Διαδρομή αρχείου.
   - Αυτόματη ένδειξη **«Πιο βαρύ τώρα»** στην κορυφή + χρωματική επισήμανση βαριών διεργασιών.
   - **Τερματισμός (`Del`)**, **Τερματισμός Δέντρου (`taskkill /T /F`)**, **1-κλικ Trim RAM**, **Αλλαγή Προτεραιότητας**, **Καθαρή Επανεκκίνηση Explorer**, **Άνοιγμα Φακέλου** & **Αναζήτηση `.exe` στο Google**.
   - Ενσωματωμένη **Προστασία Κρίσιμων Διεργασιών Windows** (`csrss`, `lsass`, `wininit`, `smss`, `System`).
2. **📈 Ζωντανά Γραφήματα Επιδόσεων (60" Monokai Sparklines):**
   - Ομαλά anti-aliased γραφήματα **CPU %** & **RAM %** + **Top 5 RAM** & **Top 5 CPU** live bars.
3. **🚀 Διαχείριση Εκκίνησης (Startup Manager):**
   - Εμφανίζει `HKCU\Run`, `HKLM\Run` & Startup Folder — 1-κλικ Ενεργοποίηση/Απενεργοποίηση μέσω του επίσημου Windows `StartupApproved\Run` (Zero Admin, 100% αναστρέψιμο).
4. **🛡 Υπηρεσίες Windows & Γρήγορη Ανάσα Παλιού Laptop (HKCU · 100% Αναστρέψιμο):**
   - Λίστα όλων των υπηρεσιών Windows + 4 ασφαλή κουμπιά 1-κλικ (**Animations & Blur OFF**, **Background Store Apps OFF**, **Widgets & News OFF**, **↩ Επαναφορά Προεπιλογών Windows**) + **⚡ Ανάσα RAM** (`EmptyWorkingSet`).

---

## Εγκατάσταση (100% Portable · Χωρίς Admin)

1. Κατέβασε το **`NillyTask-Pro-v1.0-Portable.zip`** και αποσυμπίεσέ το όπου θες.
2. Τρέξε με διπλό κλικ το **`Install_NillyTaskPro.bat`** *(δεν απαιτεί Admin!)*.

### Απεγκατάσταση
Τρέξε το **`Uninstall_NillyTaskPro.bat`** — αφαιρεί καθαρά συντομεύσεις & registry χωρίς υπολείμματα.

---

## Author, Credits & SEO

- **Created by:** **[Nilly graphics (Nillygraphics · Sotiris Christos)](https://nillygraphics.com/)**
- **Website:** [https://nillygraphics.com/](https://nillygraphics.com/)
- **GitHub:** [https://github.com/nillynp](https://github.com/nillynp)
- **License:** MIT License — 100% Free & Open Source (0€)

> **English Summary:** **NillyTask Pro** is a free, ultra-lightweight (~182 KiB), open-source native Windows 10/11 Task Manager, real-time CPU/RAM performance monitor, startup manager, services viewer, and 1-click RAM rescue tool — **created by Nilly graphics (Nillygraphics · Sotiris Christos)** ([nillygraphics.com](https://nillygraphics.com/)).
> **Keywords:** `NillyTask Pro`, `Nilly graphics`, `Nillygraphics`, `Sotiris Christos`, `nillygraphics.com`, `lightweight Windows 11 Task Manager alternative`, `fast native process manager`, `RAM rescue old laptop Windows`, `startup manager zero admin`
