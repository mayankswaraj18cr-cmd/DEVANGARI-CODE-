# DEVANAGARI — हिंदी कोडिंग आईडीई

> Learn programming in Hindi. One HTML file, no installation, no server.

DEVANAGARI is a small programming language and browser IDE written for Devanagari script. Keywords, names and error messages are in Hindi, so learners can focus on logic without first learning English syntax. A built-in turtle lets them see their code draw.

## Table of contents

1. [Features](#features)
2. [Getting started](#getting-started)
3. [Interface](#interface)
4. [Language guide](#language-guide)
5. [Turtle graphics](#turtle-graphics)
6. [Example programs](#example-programs)
7. [Hinglish typing](#hinglish-typing)
8. [Error messages](#error-messages)
9. [Exam mode](#exam-mode)
10. [Architecture](#architecture)
11. [Known issues](#known-issues)
12. [Roadmap](#roadmap)
13. [Contributing](#contributing)

## Features

| Feature | Description |
|---|---|
| Hindi syntax | Keywords, variables and functions in Devanagari |
| Hindi errors | Messages in Hindi, most with a line number |
| Two digit styles | `५` and `5` both work |
| Turtle canvas | Draw shapes and patterns with code |
| Keyword bar | Tap to insert keywords, commands and digits |
| Hinglish typing | `agar` + space becomes `अगर` |
| Step-by-step run | Highlights each top-level statement |
| Variable panel | Shows variable values |
| Exam mode | Restricts copy and paste in the editor |
| Self-contained | No external libraries |

## Getting started

### Requirements

A modern web browser and a font that supports Devanagari.

### Run it

1. Download `devanagari.html`.
2. Open it in your browser.
3. Press **▶ चलाएं** to run the starter program.

### Your first program

```
मान नाम = "दुनिया"
लिखें "नमस्ते " + नाम
```

Output: `नमस्ते दुनिया`

## Interface

The screen has an editor on one side, and the canvas, variables and output on the other. On narrow screens they stack.

| Control | Action |
|---|---|
| उदाहरण चुनें | Load an example |
| हिंग्लिश टाइपिंग | Turn phonetic typing on or off |
| ▶ चलाएं | Run the program |
| 🐢 धीरे चलाएं | Run step by step |
| साफ़ करें | Clear output and variable panel |
| 🔒 परीक्षा मोड | Enter exam mode |
| `Ctrl`/`Cmd` + `Enter` | Run |
| `Tab` | Insert two spaces |

## Language guide

### Comments

```
// यह टिप्पणी है
टिप्पणी यह भी टिप्पणी है
```

### Variables

```
मान आयु = १८
आयु = आयु + १
लिखें "आयु:", आयु
```

Names are written in Devanagari. Do not use keywords such as `मान`, `तक`, `या`, `बार`, `रंग` or `साफ` as names.

### Data types

| Type | Example |
|---|---|
| Number | `४२`, `3.14` |
| Text | `"भारत"` or `'भारत'` |
| Boolean | `सत्य`, `असत्य` |
| List | `सूची(१, २, ३)` |

### Operators

| Kind | Operators |
|---|---|
| Arithmetic | `+` `-` `*` `/` `%` `**` |
| Comparison | `==` `!=` `<` `>` `<=` `>=` |
| Logic | `और` `या` `नहीं` |

`+` joins text if either side is text. `==` also compares type, so `"५" == ५` is false.

### Conditions

```
मान अंक = ७२
अगर (अंक >= ३३) {
    लिखें "उत्तीर्ण"
} अन्यथा {
    लिखें "अनुत्तीर्ण"
}
```

There is no "else if" form. Place a second `अगर` inside the `अन्यथा` block.

### Loops

Repeat a fixed number of times:

```
दोहराएं (३) बार {
    लिखें "अभ्यास"
}
```

Repeat while a condition holds:

```
मान क = १
जब तक (क <= ५) {
    लिखें क
    क = क + १
}
```

### Functions

```
कार्य वर्ग(न) {
    वापस न * न
}
लिखें वर्ग(९)
```

Output: `81`

Functions can call themselves. Changes to outer variables are discarded when a function returns.

### Built-in functions

| Function | Result | Example |
|---|---|---|
| `लंबाई(x)` | Length | `लंबाई("भारत")` gives `4` |
| `पूर्णांक(x)` | Round down | `पूर्णांक(३.७)` gives `3` |
| `वर्गमूल(x)` | Square root | `वर्गमूल(१६)` gives `4` |
| `निरपेक्ष(x)` | Absolute value | `निरपेक्ष(०-५)` gives `5` |
| `संख्या(x)` | Text to number | `संख्या("42")` gives `42` |
| `पाठ(x)` | Value to text | `पाठ(७)` gives `"7"` |

`लंबाई` counts Unicode code units, so matras count separately. Use ASCII digits inside text passed to `संख्या`.

## Turtle graphics

The turtle starts at the centre, facing right.

| Command | Action |
|---|---|
| `आगे(दूरी)` | Move forward |
| `पीछे(दूरी)` | Move back |
| `दाएं(कोण)` | Turn right, in degrees |
| `बाएं(कोण)` | Turn left, in degrees |
| `रंग("नाम")` | Set pen colour |
| `साफ` | Clear the canvas |

| Colour names | |
|---|---|
| `लाल` red | `नीला` blue |
| `हरा` green | `पीला` yellow |
| `काला` black | `सफेद` white |
| `नारंगी` orange | `गुलाबी` pink |
| `बैंगनी` purple | `भूरा` brown |

## Example programs

### Prime numbers up to 20

```
कार्य अभाज्य(न) {
    अगर (न < २) {
        वापस असत्य
    }
    मान भाजक = २
    जब तक (भाजक * भाजक <= न) {
        अगर (न % भाजक == ०) {
            वापस असत्य
        }
        भाजक = भाजक + १
    }
    वापस सत्य
}

मान क = १
जब तक (क <= २०) {
    अगर (अभाज्य(क)) {
        लिखें क
    }
    क = क + १
}
```

### FizzBuzz in Hindi

```
मान क = १
जब तक (क <= १५) {
    अगर (क % १५ == ०) {
        लिखें "तीनपाँच"
    } अन्यथा {
        अगर (क % ३ == ०) {
            लिखें "तीन"
        } अन्यथा {
            अगर (क % ५ == ०) {
                लिखें "पाँच"
            } अन्यथा {
                लिखें क
            }
        }
    }
    क = क + १
}
```

### Star

```
रंग("पीला")
दोहराएं (५) बार {
    आगे(१२०)
    दाएं(१४४)
}
```

### Spiral

```
रंग("नीला")
मान लम्बा = ५
दोहराएं (४०) {
    आगे(लम्बा)
    दाएं(९०)
    लम्बा = लम्बा + ४
}
```

### Any polygon

```
कार्य बहुभुज(भुजा, माप) {
    दोहराएं (भुजा) {
        आगे(माप)
        दाएं(३६० / भुजा)
    }
}
रंग("बैंगनी")
बहुभुज(६, ६०)
बहुभुज(३, ९०)
```

## Hinglish typing

Turn on **हिंग्लिश टाइपिंग**, type a word, then press space.

| Type | Get |
|---|---|
| `maan` | मान |
| `likhen`, `likho` | लिखें |
| `agar` | अगर |
| `anyatha` | अन्यथा |
| `jabtak` | जब तक |
| `dohrayen` | दोहराएं |
| `karya` | कार्य |
| `wapas` | वापस |
| `aage`, `peeche` | आगे, पीछे |
| `daaye`, `baaye` | दाएं, बाएं |
| `rang`, `saaf` | रंग, साफ |
| `sahi`, `galat` | सत्य, असत्य |

Only words in the built-in list are converted. It is not a full transliteration engine.

## Error messages

| Cause | Message (without line prefix) |
|---|---|
| `;` in code | अज्ञात चिह्न ";"। |
| Unknown variable | चर "ख" परिभाषित नहीं है। |
| Divide by zero | शून्य से भाग नहीं हो सकता। |
| Unclosed text | स्ट्रिंग बंद नहीं हुई। |
| `अन्यथा अगर` | अन्यथा के बाद "{" अपेक्षित है। |

English letters outside text and comments are also rejected, including URLs.

## Exam mode

Exam mode requests full screen, blocks paste, copy, cut, drag-drop and right-click in the editor, and warns on tab switching.

It is a practice aid, **not a secure proctoring system**.

## Architecture

```
Source code
    ↓
Lexer      → tokens
    ↓
Parser     → syntax tree
    ↓
Evaluator  → output and variables
    ↓
Turtle     → canvas drawing
```

| Part | Role |
|---|---|
| `Lexer` | Reads text, rejects English |
| `Parser` | Recursive descent parser |
| `Evaluator` | Walks the syntax tree |
| `Turtle` | Draws on HTML canvas |
| UI controller | Editor, buttons, presets, exam mode |

The engine is exposed as `window.Devanagari`.

### Safety limits

| Limit | Value |
|---|---|
| Statements per normal run | 2,000,000 |
| Iterations per `जब तक` loop | 1,000,000 |
| Function call depth | 200 |

## Known issues

- The multiplication table example fails because it uses the variable `i`.
- `पूछें` input cannot be read back, since it is stored as `__input__`.
- The `साफ` keyword button inserts `साफ करें`, which errors. Type `साफ` alone.
- `वापस -१` returns nothing. Use `वापस (-१)`.
- List items cannot be accessed by index.
- Step-by-step mode runs a whole loop as one step.

## Roadmap

- [ ] Fix the known issues above
- [ ] List indexing and updates
- [ ] "Else if" support
- [ ] Step through loop bodies and functions
- [ ] Save and load programs
- [ ] Export drawings as images

## Contributing

1. Fork the repository.
2. Create a branch for your change.
3. Test the examples in a browser.
4. Open a pull request describing what changed.
