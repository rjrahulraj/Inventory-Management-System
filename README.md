# 📦 Inventory Management System (Full Stack)

A complete **Full Stack Inventory Management System** built using modern technologies with a scalable architecture.  
This system helps manage products, sellers, purchases, and sales with powerful analytics and authentication.

🌐 **Live Site:**  
👉 https://inventory-navy.vercel.app  

---

# 🛠️ Tech Stack

## 🔙 Backend
- TypeScript  
- Node.js  
- Express.js  
- MongoDB  
- Mongoose  
- Zod (Schema Validation)

## 🎨 Frontend
- TypeScript  
- React  
- Redux Toolkit  
- Ant Design  
- Zod  
- Recharts  
- React Hook Form  
- SweetAlert2  
- React Router DOM  

---

# ✨ Features

## 🔐 Authentication
- Register new account  
- Login with existing account  
- JWT-based secure authentication  

---

## 👤 Profile Management
- Update profile information  
- Change password  

---

## 📦 Product Management

### Create
- Create new product with detailed information  
- Create Seller  
- Create Product Category  
- Create Product Brand  

### Manage Products
- View all products of logged-in user  
- Filter and search using multiple fields  
- Pagination support  
- Update existing product  
- Delete existing product  
- Create product variants  
- Sell products  

---

## 💰 Sales Management
- View all sales with pagination  
- Update sale data  
- Delete sale data  

---

## 🧑‍💼 Seller Management
- View all sellers with pagination  
- Update seller data  
- Delete seller data  

---

## 🛒 Purchase Management
- View all purchases with pagination  
- Update purchase data  
- Delete purchase data  

---

## 📊 Sales History & Analytics
View sales history categorized by:
- Yearly  
- Monthly  
- Weekly  
- Daily  

---

# 🗂️ Project Structure

inventory-management-system/
│
├── asset/
│
├── client/                     # Frontend (React + TypeScript)
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   │   ├── Charts/
│   │   │   ├── layout/
│   │   │   ├── modal/
│   │   │   ├── product/
│   │   │   ├── query-filters/
│   │   │   ├── tables/
│   │   │   ├── CustomInput.tsx
│   │   │   ├── Loader.tsx
│   │   │   └── SearchInput.tsx
│   │   ├── constant/
│   │   ├── lib/
│   │   ├── pages/
│   │   ├── redux/
│   │   ├── routes/
│   │   ├── types/
│   │   ├── utils/
│   │   ├── App.tsx
│   │   ├── main.tsx
│   │   └── index.css
│
├── server/                     # Backend (Node + Express + TS)
│   ├── src/
│   │   ├── config/
│   │   ├── constant/
│   │   ├── errors/
│   │   ├── interfaces/
│   │   ├── lib/
│   │   ├── middlewares/
│   │   ├── modules/
│   │   ├── routes/
│   │   ├── utils/
│   │   ├── app.ts
│   │   └── server.ts
│   ├── .env.default
│   ├── tsconfig.json
│   ├── package.json
│   └── vercel.json
│
└── README.md





# 🖼️ Application Pages

Below are some UI previews of the application:

./asset/1.png
./asset/2.png
./asset/3.png
./asset/4.png
./asset/5.png



# 🚀 How To Run Locally

1️⃣ Clone the Repository

```bash
git clone <your-repository-url>
cd inventory-management-system


2️⃣ Setup Backend
Create .env file inside server folder
NODE_ENV=dev
PORT=8000
DATABASE_URL=your_mongodb_uri
JWT_SECRET=your_secret_key

Install dependencies and start backend
cd server
npm install
npm run dev


Backend will run at:
👉 http://localhost:8000

3️⃣ Setup Frontend
Create .env file inside client folder
VITE_BASE_URL=http://localhost:8000/api/v1

Install dependencies and start frontend
cd client
npm install
npm run dev


Frontend will run at:
👉 http://localhost:5173
 (default Vite port)

🔐 Environment Variables Summary
Backend (server/.env)

NODE_ENV

PORT

DATABASE_URL

JWT_SECRET

Frontend (client/.env)

VITE_BASE_URL