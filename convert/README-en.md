🌐 **English** | [Português](README.md)

# 💱 Convert

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## 📖 About the Project

Convert is a web page for converting US dollars, euros, and British pounds to Brazilian reais.

Enter an amount, select a currency, and submit the form to see the result formatted in reais. The exchange rates are defined directly in JavaScript and are not updated by an external service.

The project was developed as part of Rocketseat's full-stack learning path.

## 📑 Table of Contents

- [About the Project](#-about-the-project)
- [Table of Contents](#-table-of-contents)
- [Screenshot](#-screenshot)
- [Features](#-features)
- [Technologies Used](#-technologies-used)
- [Design Highlights](#-design-highlights)
- [Project Structure](#-project-structure)
- [View the Project](#-view-the-project)
- [Prerequisites and How to Use](#prerequisites-and-how-to-use)
- [Currencies Included](#-currencies-included)
- [Suggested Improvements](#-suggested-improvements)
- [Author and Credits](#-author-and-credits)

## 📸 Screenshot

![Convert currency converter screen](img/screenshot.png)

## 🎯 Features

- **Convert currencies to reais:** calculates the value in reais for US dollars, euros, or British pounds using rates defined in the code.
- **Restrict input to numbers:** removes non-digit characters from the amount field.
- **Format the result:** displays values in the Brazilian currency format.

## 🛠️ Technologies Used

- **HTML:** structures the form, currency options, and result area.
- **CSS:** styles the page, including the form, colors, spacing, and element states.
- **JavaScript:** handles input, selects the exchange rate, and calculates and formats the result.

## 🎨 Design Highlights

- **Colors:** dark blue and purple backgrounds, with a blue button and light text.
- **Typography:** the stylesheet sets Inter as the main font and IBM Plex Mono for the exchange rate. The HTML imports Roboto and IBM Plex Mono from Google Fonts.
- **Layout:** a centered form inside a card, with the result displayed below after conversion.
- **Visual elements:** a background image and an arrow icon in the currency selector.

## 📂 Project Structure

```text
convert/
├── img/                 # Images and icons used on the page
│   ├── bg.png
│   ├── check.svg
│   ├── chevron-down.svg
│   ├── logo.svg
│   └── screenshot.png
├── index.html           # Page structure
├── scripts.js           # Conversion logic
├── styles.css           # Page styles
├── README.md            # Documentation in Portuguese
└── README-en.md         # Documentation in English
```

## 🌐 View the Project

[Open Convert in a browser](https://erikaestudar.github.io/course-project-js/convert/index.html)

<a id="prerequisites-and-how-to-use"></a>

## 📋 Prerequisites and 📝 How to Use

**Prerequisite:** a web browser.

1. Open the project's `convert` folder.
2. Open `index.html` in a browser. If preferred, use a local server extension in your editor.

## 🗂️ Currencies Included

### 1. US Dollar

The converter can convert US dollars to reais. The script uses the fixed rate `USD = 5.63`.

### 2. Euro

Euros can also be converted to reais, using the fixed rate `EUR = 6.44`.

### 3. British Pound

The British pound option uses the fixed rate `GBP = 7.64` to calculate the value in reais.

## 🚀 Suggested Improvements

- [ ] Fetch updated exchange rates from an external service.
- [ ] Allow decimal amounts in the input field.
- [ ] Add tests for the calculations and value formatting.

## 👩‍💻 Author and Credits

Developed by Erika Sugawara as a project for Rocketseat's full-stack learning path.

- **GitHub:** [@Erikaestudar](https://github.com/Erikaestudar)
- **LinkedIn:** [Erika Sugawara](https://www.linkedin.com/in/erika-sugawara/)
- **Course:** [Rocketseat, full-stack learning path](https://app.rocketseat.com.br/jornada/full-stack/conteudos)

**Developed with ❤️ as an educational project**
