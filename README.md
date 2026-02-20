# 🚀 STEP Project Vite React
## Create project
```
 npm create vite@latest my-app -- --template react
```

Install dependency
```
cd my-app
npm install react-router-dom
npm install axios
npm install
```

Run project
```
npm run dev
```

## Install Tailwind
```
npm install tailwindcss @tailwindcss/vite
```
or 
```
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

## Configure Vite
- Open vite.config.js
- Update:
```
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [
    react(),
    tailwindcss(),
  ],
})
```

if use postcss
- Edit `tailwind.config.js`
```
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

edit `scr/index.css`
```
@tailwind base;
@tailwind components;
@tailwind utilities;
```

## Add Tailwind to CSS
- Open file
```
src/index.css
```

- Delete all, and replace:
```
@import "tailwindcss";
```
