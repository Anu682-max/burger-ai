# Burger AI - Монгол бургер захиалгын систем

🍔 **Burger AI** нь монгол хэл дээрх хамгийн шинэлэг бургер захиалгын вэб програм юм. React frontend болон Firebase backend ашиглан бүтээгдсэн.

## Онцлог

### Хэрэглэгчийн функц
- 🏗️ **Өөрийн бургер бүтээх**: Олон төрлийн орцуудаас сонгож дуртай бургерээ бүтээнэ үү
- ⚡ **Хурдан захиалга**: Хэдхэн товчлуураар хурдан захиалга өгнө үү
- 👤 **Хэрэглэгчийн эрх**: Нэвтэрч орж өөрийн захиалгуудыг харна уу
- 📱 **Responsive дизайн**: Утас, таблет, компьютер дээр төгс ажиллана

### Админы функц
- 📊 **Удирдлагын самбар**: Захиалгуудын статистик, орлогын тайлан
- ✅ **Захиалга баталгаажуулах**: Захиалгуудыг баталгаажуулж статус өөрчлөх
- 🚚 **Хүргэлт удирдах**: "Бэлтгэж байна" -> "Бэлэн болсон" -> "Хүргэгдсэн"
- 📈 **Бизнесийн аналитик**: Борлуулалтын тайлан, хамгийн их захиалагдсан орцууд

## Технологи

- **Frontend**: React 18 + TypeScript
- **Backend**: Firebase (Firestore Database + Authentication)
- **Styling**: CSS3 with Flexbox & Grid
- **Routing**: React Router v6
- **Language**: Монгол хэл (Mongolian)

## Суулгах заавар

### Шаардлага
- Node.js (v16 эсвэл түүнээс дээш)
- npm эсвэл yarn
- Firebase project

### 1. Repository татах
```bash
git clone <repository-url>
cd BURGER-AI
```

### 2. Dependencies суулгах
```bash
npm install
```

### 3. Firebase тохиргоо

#### 3.1. Firebase Project үүсгэх
1. **[Firebase Console](https://console.firebase.google.com/)** дээр нэвтэрнэ үү
2. **"Add project"** товч дээр дарж шинэ төсөл үүсгэнэ үү
3. Project нэр: `burger-ai-mn` (эсвэл таны дуртай нэр)
4. Google Analytics идэвхжүүлэх (сонголт)

#### 3.2. Authentication тохируулах
1. Firebase project дотроос **"Authentication"** хэсэгт орно уу
2. **"Get started"** товч дээр дарна уу
3. **"Sign-in method"** табт орж:
   - **Email/Password** идэвхжүүлнэ үү
   - **Email link (passwordless sign-in)** хаана уу

#### 3.3. Firestore Database үүсгэх
1. **"Firestore Database"** хэсэгт орно уу
2. **"Create database"** товч дээр дарна уу
3. **"Start in test mode"** сонгоно уу (эхлээд)
4. Байршил сонгоно уу: **asia-northeast1** (Япон - хамгийн ойр)

#### 3.4. Web App бүртгэх
1. Project overview хуудаснаас **"</>"** (Web) дээр дарна уу
2. App nickname: `burger-ai-web`
3. **"Register app"** дээр дарна уу
4. Firebase config обжект хуулна уу

#### 3.5. Config файл тохируулах
`src/config/firebase.ts` файл дотор Firebase config мэдээллээ оруулна уу:

```typescript
// Firebase конфигурацийн загвар
const firebaseConfig = {
  apiKey: "AIzaSyC...", // Таны API key
  authDomain: "burger-ai-mn.firebaseapp.com",
  projectId: "burger-ai-mn",
  storageBucket: "burger-ai-mn.appspot.com",
  messagingSenderId: "123456789012",
  appId: "1:123456789012:web:abcdef123456"
};
```

#### 3.6. Firestore Database дүрэм тохируулах
Firestore Console дээр **"Rules"** табт орж дараах дүрмийг оруулна уу:

**🟢 Test Mode Rules (Туршилтын зорилгоор):**
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Test mode - бүх нэвтэрсэн хэрэглэгч read/write эрхтэй
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

**🔒 Production Rules (Аюулгүй production-д):**
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Orders collection
    match /orders/{orderId} {
      // Хэрэглэгч өөрийн захиалгыг унших
      allow read: if request.auth != null && 
        (request.auth.token.email == resource.data.customerEmail ||
         request.auth.token.email in ['admin@burger.mn', 'admin@gmail.com']);
      
      // Шинэ захиалга үүсгэх
      allow create: if request.auth != null;
      
      // Зөвхөн admin засварлах боломжтой
      allow update: if request.auth != null && 
        request.auth.token.email in ['admin@burger.mn', 'admin@gmail.com'];
      
      // Delete зөвшөөрөхгүй
      allow delete: if false;
    }
  }
}
```

⚠️ **Анхаарах нь**: Эхлээд Test Mode rules ашиглаж, дараа нь Production rules руу шилжүүлнэ үү.

#### 3.7. Хэрэглэгчийн эрх тохируулах
Firebase Authentication-д admin хэрэглэгч нэмэх:

1. **Authentication > Users** хэсэгт орно уу
2. **"Add user"** дээр дарна уу
3. Админ эмэйл: `admin@burger.mn`
4. Нууц үг: `admin123456`

#### 3.8. Environment файл (сонголт)
`.env` файл үүсгэж Firebase config-г аюулгүй хадгална уу:

```bash
REACT_APP_FIREBASE_API_KEY=your-api-key
REACT_APP_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
REACT_APP_FIREBASE_PROJECT_ID=your-project-id
REACT_APP_FIREBASE_STORAGE_BUCKET=your-project.appspot.com
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=123456789
REACT_APP_FIREBASE_APP_ID=your-app-id
```

### 4. Админ эрх тохируулах
`src/contexts/AuthContext.tsx` файл дотор админ эмэйлүүдийг нэмнэ үү:
```typescript
const adminEmails = ['admin@burger.mn', 'your-admin@email.com'];
```

### 5. Ажиллуулах
```bash
# Development server
npm start

# Production build
npm run build
```

## Туршиж үзэх

### Demo режим
Туршиж үзэхийн тулд дараах эмэйл хаягуудыг ашиглаж болно:

- **Админ**: admin@burger.mn / 123456
- **Хэрэглэгч**: user@burger.mn / 123456  
- **Demo**: demo@burger.mn / 123456

*Анхаарах нь: Эдгээр хаягууд зөвхөн туршилтын зорилгоор юм.*

### Live Demo
🌐 **Live Demo**: [https://burger-ai-mn.web.app](https://burger-ai-mn.web.app) *(Тун удахгүй)*

### Screenshots
*TODO: Add screenshots*
- 🏠 Нүүр хуудас
- 🍔 Бургер бүтээх хэсэг  
- 📱 Responsive дизайн
- ⚙️ Админ панел

## Файлын бүтэц

```
src/
├── components/         # Дахин ашиглагдах компонентууд
│   ├── Header.tsx
│   └── Header.css
├── contexts/          # React Context (Authentication)
│   └── AuthContext.tsx
├── pages/             # Хуудсууд
│   ├── Home.tsx       # Нүүр хуудас
│   ├── BurgerBuilder.tsx  # Бургер бүтээх
│   ├── Login.tsx      # Нэвтрэх/бүртгүүлэх
│   ├── Orders.tsx     # Хэрэглэгчийн захиалгууд
│   ├── AdminPanel.tsx # Админ панел
│   └── *.css          # Стайл файлууд
├── config/            # Тохиргоо
│   └── firebase.ts    # Firebase тохиргоо
├── types/             # TypeScript типүүд
│   └── index.ts
└── App.tsx            # Үндсэн апп
```

## Хөгжүүлэлтийн төлөвлөгөө

### Phase 1: MVP ✅
- [x] Үндсэн бургер бүтээх функц
- [x] Хэрэглэгчийн эрх удирдлага
- [x] Захиалга өгөх систем
- [x] Админы панел

### Phase 2: Нэмэлт функц
- [ ] QR код захиалга
- [ ] Төлбөрийн систем интеграци
- [ ] Push notification
- [ ] Email баталгаажуулалт
- [ ] Бургерийн зураг оруулах

### Phase 3: Хөгжүүлсэн функц
- [ ] AI-аар бургер санал болгох
- [ ] Хэрэглэгчийн дуртай орцууд
- [ ] Хүргэлтийн байршил мөрдөх
- [ ] Борлуулалтын тайлан

## Асуудал шийдэх (Troubleshooting)

### Firebase холболтын асуудал
```bash
# Алдаа: Firebase project тохируулагдаагүй
Error: Firebase configuration not found
```
**Шийдэл**: `src/config/firebase.ts` файлд зөв config мэдээлэл оруулсан эсэхээ шалгана уу.

### Authentication асуудал
```bash
# Алдаа: Хэрэглэгч нэвтэрч чадахгүй
Error: auth/user-not-found
```
**Шийдэл**: Firebase Console дээр хэрэглэгч бүртгэгдсэн эсэхээ шалгана уу.

### Firestore permission асуудал
```bash
# Алдаа: Өгөгдөл унших эрхгүй
Error: Insufficient permissions
```
**Шийдэл**: Firestore Rules зөв тохируулсан эсэхээ шалгана уу.

### Port асуудал
```bash
# Алдаа: Port 3000 ашиглагдаж байна
Something is already running on port 3000
```
**Шийдэл**: Өөр port ашиглана уу:
```bash
PORT=3001 npm start
```

## Deployment (Хост хийх)

### Firebase Hosting
```bash
# Firebase CLI суулгах
npm install -g firebase-tools

# Firebase-д нэвтрэх
firebase login

# Project эхлүүлэх
firebase init hosting

# Build хийх
npm run build

# Deploy хийх
firebase deploy
```

### Netlify Deployment
1. [Netlify](https://netlify.com) дээр бүртгүүлнэ үү
2. GitHub repository холбоно уу
3. Build command: `npm run build`
4. Publish directory: `build`
5. Environment variables нэмнэ үү

### Vercel Deployment
```bash
# Vercel CLI суулгах
npm install -g vercel

# Deploy хийх
vercel

# Environment variables тохируулах
vercel env add
```

## Хөгжүүлэлтийн зөвлөмж

### Code Style
- **ESLint** болон **Prettier** ашиглана уу
- **TypeScript** strictly дагаж мөрдөнө үү
- Component нэрийг **PascalCase**-ээр бичнэ үү

### Git Workflow
```bash
# Feature branch үүсгэх
git checkout -b feature/new-feature

# Commit message
git commit -m "feat: add burger customization"

# Pull request үүсгэх
git push origin feature/new-feature
```

### Performance Optimization
- **React.memo()** ашиглан component мемо хийх
- **useCallback()** болон **useMemo()** ашиглах
- Images optimize хийх
- **Lazy loading** ашиглах

## API Reference

### Orders Collection
```typescript
interface Order {
  id: string;
  userId: string;
  customerName: string;
  customerPhone: string;
  items: BurgerItem[];
  totalPrice: number;
  status: 'pending' | 'preparing' | 'ready' | 'delivered';
  orderTime: Timestamp;
  deliveryAddress?: string;
}
```

### User Authentication
```typescript
interface User {
  uid: string;
  email: string;
  displayName?: string;
  isAdmin: boolean;
}
```

## Дэмжлэг болон хөгжүүлэлт

### Contributing Guidelines
1. **Fork** хийж өөрийн copy үүсгэнэ үү
2. **Feature branch** үүсгэнэ үү: `git checkout -b feature/amazing-feature`
3. **Commit** хийнэ үү: `git commit -m 'feat: add amazing feature'`
4. **Push** хийнэ үү: `git push origin feature/amazing-feature`
5. **Pull Request** үүсгэнэ үү

### Development Environment
```bash
# Node.js шалгах
node --version  # v16+ шаардлагатай

# npm эсвэл yarn
npm --version
# эсвэл
yarn --version

# Git шалгах
git --version
```

### Testing
```bash
# Unit tests ажиллуулах
npm test

# Coverage report
npm run test:coverage

# E2E tests
npm run test:e2e
```

### Code Quality
```bash
# ESLint шалгах
npm run lint

# Prettier форматлах
npm run format

# Type checking
npm run type-check
```

### Docker Support
```dockerfile
# Dockerfile
FROM node:16-alpine

WORKDIR /app
COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

EXPOSE 3000
CMD ["npm", "start"]
```

```bash
# Docker ашиглах
docker build -t burger-ai .
docker run -p 3000:3000 burger-ai
```

### Хөгжүүлэлтийн Roadmap

#### Phase 1: Core Features ✅
- [x] Үндсэн бургер бүтээх функц
- [x] Хэрэглэгчийн эрх удирдлага  
- [x] Захиалга өгөх систем
- [x] Админы панел

#### Phase 2: Enhanced Features 🚧
- [ ] QR код захиалга
- [ ] Төлбөрийн систем (Монпэй, QPay)
- [ ] Push notification
- [ ] Email баталгаажуулалт
- [ ] Бургерийн зураг оруулах
- [ ] Хэрэглэгчийн review система

#### Phase 3: Advanced Features 🔮
- [ ] AI-аар бургер санал болгох
- [ ] Хэрэглэгчийн дуртай орцууд
- [ ] Хүргэлтийн байршил мөрдөх (GPS tracking)
- [ ] Борлуулалтын тайлан dashboard
- [ ] Multi-language support
- [ ] Mobile app (React Native)

#### Phase 4: Enterprise Features 🏢
- [ ] Franchise management
- [ ] Inventory management
- [ ] Staff management system
- [ ] Kitchen display system
- [ ] POS system integration
- [ ] Advanced analytics & reporting

## License

MIT License - Дэлгэрэнгүй мэдээллийг LICENSE файлаас үзнэ үү.

---

**Burger AI** - Монголын хамгийн амттай бургерийг цахимаар захиална уу! 🍔🇲🇳
