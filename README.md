<img width="954" height="504" alt="Assembrain Logo" src="https://github.com/user-attachments/assets/71d4d12b-40c1-4207-95c9-8e011c27a11f" />


# Assembrain & Assembrain Engine

A hybrid **Assembly + Brainfuck** esoteric programming language and **Fantasy Computer** built entirely inside Scratch.

**Assembrain** (and its runtime environment, the **Assembrain Engine**) started as a personal learning challenge: understanding in practice how programming languages, parsers, and computer architectures work under the hood. What began as an *esolang* in Scratch evolved into a complete Fantasy Computer featuring a visual code editor, text-based save/load system, function call stack, indexed graphics, and asynchronous audio.

🎮 **Play / Run online on Scratch:** [Assembrain Engine](https://scratch.mit.edu/projects/1444020098/)  
⚠️ *Remember to enable **Turbo Mode** (`Shift + Click` on the Green Flag) before running!*

---

## ✨ Key Features
* **32,768 Dynamic RAM Cells:** Indexed from `1` to `32768`, capable of storing numbers, strings, or any Scratch list data type.
* **Brainfuck-Style Tape Operators:** Navigate memory inline using `$V` (current cell), `$>` (move right), `$<` (move left), or `$N` (jump to cell `N`).
* **30 Instructions (ISA):** Full support for math (`ADD`, `SUB`, `MULT`, `DIV`, `MOD`, `POW`, `RNG`, trigonometry), logic gates (`AND`, `OR`, `NOT`), conditionals (`CTJ`, `CFJ`), subroutines (`FUNC`, `CALL`, `RETURN`), input (`ITJ`, `IFJ`), graphics (`DRAW`, `PRINT`, `DCONF`, `BGC`, `CLS`), and async MIDI sound (`NOTE`).
* **16-Color Indexed Palette:** Retro-inspired color system with sprite scaling and rotation modes.
* **Inline Comments:** Anything written after `END` on the same line is ignored by the interpreter.

---

## 🛠️ External Tools Included in This Repository
If you prefer writing code outside the built-in Scratch editor, this repository includes external tools (created with AI assistance):

1. **`conversor.html` (Bilingual Web Converter — EN / PT-BR):**  
   Download and open it in any browser to write `.asb` code with real-time syntax highlighting, line numbers, and one-click conversion (`"` and `¬` formatting) ready to paste into the Assembrain Engine (`Q + A + X`).
2. **`Assembrain_VSCode.zip` (VS Code Extension):**  
   Extract the `.vsix` file, open VS Code, go to the **Extensions** tab (`Ctrl + Shift + X`), click `...` -> **Install from VSIX...** to get full syntax highlighting and custom file icons for `.asb` files.
3. **`Assembrain_NotepadPP.xml` (Notepad++ Syntax Highlighting):**  
   In Notepad++, go to **Language** -> **User Defined Language** -> **Define your language...** -> **Import...** and select the XML file.

---

## ⌨️ Built-in Editor Shortcuts

| Shortcut | Action | Notes |
| :--- | :--- | :--- |
| **Up / Down Arrows** | Navigate lines | Moves the `>` cursor |
| **`Q + E`** | Edit current line | Do not use `"` or `¬` |
| **`Space`** | Insert line below | Creates an empty `END` line |
| **`Z + Space`** | Insert line above | Creates an empty `END` line |
| **`Q + T`** | Delete current line | Keeps at least 1 line |
| **`Q + R`** | Run program | Compiles and starts execution |
| **`Q + A + C`** | Save code | Displays serialized text (press any key to close) |
| **`Q + A + X`** | Load code | Paste exported code string |

---

## 💻 Quick Code Example (`movement.asb`)

```text
END Simple movement example
BGC 0 END Black background
SET 0 $1 END Set X position to 0
CALL move END Call move function
CLS END
DRAW square $1 0 9 END
JMP 4 END Loop back to line 4
FUNC move END Character movement subroutine
IFJ a 11 END
SUB $1 0.2 $1 END
IFJ d 13 END
ADD $1 0.2 $1 END
RETURN END
```

**Copy-paste string for `Q + A + X`:**
```text
END Simple movement example"BGC 0 END Black background"SET 0 \$1 END Set X position to 0"CALL move END Call move function"CLS END"DRAW square \$1 0 9 END"JMP 4 END Loop back to line 4"FUNC move END Character movement subroutine"IFJ a 11 END"SUB \$1 0.2 \$1 END"IFJ d 13 END"ADD \$1 0.2 \$1 END"RETURN END"¬
```

---

## 📘 Documentation
Full reference manuals (available in **English** and **Portuguese**) with complete instruction lists and game examples can be found in this repository.
