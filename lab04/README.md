# 953261 Lab 4 — Kad Café Server (Node.js + Express 5)

| | |
|---|---|
| **Name** | _Phoomrapee Chawee_ |
| **Nickname** | _Poom_ |
| **Student ID** | _692115035_ |
| **Section** | 701 |

## How to run

```bash
cd lab04
npm install      # once, after git clone: downloads Express into node_modules
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My API

| Request | Answer |
|---|---|
| `GET /api/hello` | 200 |
| `GET /api/shop` | 200, the shop |
| `GET /api/menu` | 200 |
| `GET /api/menu/:id` | 200, 404 |
| `GET /api/orders` | 200 |
| `POST /api/orders` | 201, 404 |
| `DELETE /api/orders/:id` | 204, 404 |
| `ALL /api/*` | 404 |

## Screenshot

_Order two items on your page and take a screenshot: save it as `screenshot.png` in lab04 and it shows here._

![My Kad Café order page](screenshot.png)

## What I learned today

I learned how to install packages with `npm` and understand `package.json`.

## AI-use statement

I used Gemini to help explain error messages and structure line by line.
