# 🚀 Cal.com Installation Guide  

This guide will help you set up and run **Cal.com** on your local machine.  

---

## 📋 Prerequisites  

Before installation, make sure you have the following:  

- **Node.js** (>= 18.x)  
- **Yarn** (>= 1.22.x)  
- **PostgreSQL** (>= 14.x)  
- **Docker** (optional, for containerized setup)  
- **Git**  

---

## ⚡ Installation (Local Setup)  

1. **Clone the repository**  
   ```bash
   git clone https://github.com/calcom/cal.com.git
   cd cal.com
   ```

2. **Install dependencies**  
   ```bash
   yarn install
   ```

3. **Set up environment variables**  
   Copy the example file and configure it:  
   ```bash
   cp .env.example .env
   ```
   Update values for:  
   - `DATABASE_URL` → PostgreSQL connection string  
   - `NEXTAUTH_SECRET` → random secret string  
   - `NEXTAUTH_URL` → http://localhost:3000  

4. **Run database migrations**  
   ```bash
   yarn prisma migrate dev
   ```

5. **Start the development server**  
   ```bash
   yarn dev
   ```
   Now visit: [http://localhost:3000](http://localhost:3000) 🎉  

---

## 🐳 Installation (Docker Setup)  

1. **Clone the repository**  
   ```bash
   git clone https://github.com/calcom/cal.com.git
   cd cal.com
   ```

2. **Copy environment file**  
   ```bash
   cp .env.docker.example .env
   ```

3. **Start containers**  
   ```bash
   docker-compose up --build
   ```

4. **Access the app**  
   Open: [http://localhost:3000](http://localhost:3000)  

---

## 🛠 Troubleshooting  

- If PostgreSQL fails to connect, double-check your `.env` file.  
- Run `yarn prisma generate` if schema changes aren’t reflected.  
- Clear cache with `yarn clean && yarn install` if dependencies break.  

---

## 📖 Resources  

- [Cal.com Docs](https://docs.cal.com)  
- [Prisma Docs](https://www.prisma.io/docs/)  
- [Next.js Docs](https://nextjs.org/docs)  

---

✅ You’re all set to explore **Cal.com**!  
