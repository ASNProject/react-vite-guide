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

## Add Tailwind to CSS
- Open file
```
src/index.css
```

- Delete all, and replace:
```
@import "tailwindcss";
```
