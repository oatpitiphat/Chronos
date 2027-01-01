# Chronos

*Time, measured in love.*

A minimalist relationship timer counting every moment together since May 7, 2014.

[View the website](https://oatpitiphat.github.io/Chronos/)

## Features

- Live counter showing years, months, days, hours, minutes, and seconds.
- Total days together at a glance.
- Responsive layout for desktop and mobile.
- Poppins typography with a soft gradient background.
- Plain HTML, CSS, and JavaScript with no build step or package installation.

## Run Locally

Clone the repository:

```sh
git clone https://github.com/oatpitiphat/Chronos.git
cd Chronos
```

Open `index.html` directly in your browser, or start a local server with Python installed:

```sh
python -m http.server 8080
```

Visit [localhost:8080](http://localhost:8080).

An internet connection is needed to load Poppins from Google Fonts. A fallback font is used when it is unavailable.

## Make It Yours

Change the relationship start date in `index.html`:

```js
const START_DATE = new Date('2014-05-07T00:00:00');
```

Use a past date in `YYYY-MM-DDTHH:mm:ss` format. The timer interprets this date in the viewer's local time zone and updates every second. Total days counts complete 24-hour periods.

The same file contains the page text, colors, typography, and layout styles.

## Hosting

The site is hosted on GitHub Pages. To publish your own copy, enable **Settings > Pages > Deploy from a branch**, then select `main` and `/ (root)`.
