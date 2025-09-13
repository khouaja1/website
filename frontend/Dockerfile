# ===== Build Angular App =====
FROM node:22.14.0 AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
# Build Angular 16 app (use production flag)
#RUN npm run build --configuration production
RUN npm run build --prod
# Older syntax also works: RUN npm run build --prod

# ===== Serve with Nginx =====
FROM nginx:alpine
# ⚠️ Adjust dist folder name to match angular.json "outputPath"
COPY --from=build /app/dist/frontend /usr/share/nginx/html
EXPOSE 80
