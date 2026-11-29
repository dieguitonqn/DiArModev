FROM node:22-alpine AS base

WORKDIR /app

FROM base AS build
# Copy only package files to leverage Docker cache
COPY package*.json ./
# Install dependencies. the "ci" command is preferred for automated environments. the "c" stands for "clean" and "i" for "install"
RUN npm i
#copy all files to the working directory
COPY . .
#build the project
RUN npm run build

FROM base AS production
# Copy only the necessary files for production
COPY --from=build /app/.next ./.next
COPY --from=build /app/public ./public
COPY --from=build /app/package*.json ./
COPY --from=build /app/node_modules ./node_modules

# Expose the port the app runs on
EXPOSE 3000 
# Start the application
CMD ["npx", "next", "start"]
