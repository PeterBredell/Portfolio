# Portfolio

Source for my personal portfolio site, built with HTML, JavaScript and Tailwind CSS.

## Features

- Responsive layout
- Light and dark themes that follow the system setting
- Contact and project suggestion forms, using Web3Forms and hCaptcha

## Run locally

```bash
git clone https://github.com/PeterBredell/Portfolio.git
cd Portfolio
npm install
npx @tailwindcss/cli -i src/input.css -o src/output.css --watch
```

Open `index.html` in a browser. To receive form submissions yourself, replace the Web3Forms access key in `index.html`.

## License

[MIT](LICENSE)
