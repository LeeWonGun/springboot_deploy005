# Nginx를 사용하지 않고, 로컬에서 실행시켰던 방식으로 npm run dev를 사용하는 방법
#FROM node:24-alpine

#WORKDIR /app

# package.json을 복사해서 실행 => node_modules 생성
#COPY . .
#RUN npm install
#EXPOSE 5173

# 접근허용
#CMD [ "npm", "run", "dev", "--", "--host"  ]

# 1단계: 빌드
FROM node:24-alpine AS build
WORKDIR /app

# package.json을 통해서 의존성(패키지) 설치
COPY package.json ./

# 의존성 설치
RUN npm install

# 소스코드 복사
COPY . .

# React 애플리케이션 빌드 수행
RUN npm run build

# 2단계: 실행 환경(Nginx 환경 연결)
FROM nginx:stable-alpine

# React의 빌드 결과물을 Nginx 정적 폴더로 복사
COPY --from=build /app/dist /usr/share/nginx/html

# Nginx 기본 설정 대신 사요할 설정 파일이 있다면 추가로 COPY 해주면 됨
# COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]