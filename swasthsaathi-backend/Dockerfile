# ✅ Use Node 20 instead of 18 (for Vite & better compatibility)
FROM node:20-alpine

# Set working directory
WORKDIR /app

# Copy package files first (for caching)
COPY package.json package-lock.json* ./

# Install dependencies
RUN npm ci || npm install

# ✅ Install missing type declarations (like qrcode)
RUN npm install --save-dev @types/qrcode

# Copy rest of the project files
COPY . .

# ✅ Build TypeScript code
RUN npm run build

# Set environment variable and expose port
ENV PORT=8000
EXPOSE 8000

# ✅ Run production server
CMD ["node", "dist/index.js"]
