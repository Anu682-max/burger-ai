# Contributing Guide

## Хувь нэмэр оруулах заавар

### Ерөнхий зарчим
Burger AI төсөлд хувь нэмэр оруулахыг урьж байна! Та дараах аргаар төсөлд хувь нэмэр оруулж болно:

### 1. Repository fork хийх
```bash
# GitHub дээр fork товч дээр дарна уу
# Дараа нь өөрийн локал компьютерт татна уу
git clone https://github.com/YOUR_USERNAME/BURGER-AI.git
cd BURGER-AI
```

### 2. Development environment тохируулах
```bash
# Dependencies суулгах
npm install

# Development server эхлүүлэх
npm start
```

### 3. Feature branch үүсгэх
```bash
# Шинэ feature-д зориулсан branch үүсгэх
git checkout -b feature/your-feature-name

# Жишээ нь:
git checkout -b feature/payment-integration
git checkout -b fix/login-error
git checkout -b docs/update-readme
```

### 4. Код бичих
- **TypeScript** строго дагаж мөрдөх
- **ESLint** дүрмийг дагах
- Component нэрийг **PascalCase**-ээр бичих
- Монгол хэлний коммент, тайлбар бичих

### 5. Testing
```bash
# Unit tests ажиллуулах
npm test

# Lint шалгах
npm run lint

# Type checking
npm run type-check
```

### 6. Commit хийх
```bash
# Staged файлуудыг нэмэх
git add .

# Commit message бичих (англи хэл дээр)
git commit -m "feat: add payment integration with QPay"
git commit -m "fix: resolve login authentication error"
git commit -m "docs: update Firebase setup instructions"
```

#### Commit Message Convention
- `feat:` - Шинэ функц нэмэх
- `fix:` - Алдаа засах
- `docs:` - Документ засварлах
- `style:` - Код форматлах (логик өөрчлөхгүй)
- `refactor:` - Код рефакторинг
- `test:` - Тест нэмэх эсвэл засах
- `chore:` - Build процесс, dependencies засах

### 7. Pull Request үүсгэх
```bash
# Branch-ээ GitHub дээр push хийх
git push origin feature/your-feature-name
```

GitHub дээр "New Pull Request" товч дээр дарж дараах мэдээллийг оруулна уу:

#### PR Template
```markdown
## Өөрчлөлтийн тайлбар
- [ ] Ямар асуудлыг шийдсэн бэ?
- [ ] Ямар функц нэмсэн бэ?

## Туршилт
- [ ] Unit tests нэмсэн/засварласан
- [ ] Manual testing хийсэн
- [ ] Cross-browser testing хийсэн

## Screenshots (шаардлагатай бол)
<!-- Зураг хавсаргана уу -->

## Checklist
- [ ] Код ESLint дүрэм дагасан
- [ ] TypeScript алдаагүй
- [ ] Tests бүгд амжилттай
- [ ] Documentation шинэчилсэн
```

### 8. Code Review
- Бусад хөгжүүлэгчийн санал авна уу
- Requested changes-г засна уу
- Approved болох хүртэл хүлээнэ үү

### 9. Merge
PR approved болсны дараа maintainer merge хийнэ.

## Хөгжүүлэлтийн стандарт

### Файлын бүтэц
```
src/
├── components/          # Reusable компонентууд
├── pages/              # Route компонентууд  
├── contexts/           # React Context
├── config/             # Configuration файлууд
├── types/              # TypeScript type definitions
├── utils/              # Helper функцүүд
└── styles/             # Global CSS файлууд
```

### Naming Convention
- **Компонентууд**: PascalCase (`BurgerBuilder.tsx`)
- **Файлууд**: camelCase (`authContext.ts`)
- **Константууд**: SCREAMING_SNAKE_CASE (`API_BASE_URL`)
- **Функцүүд**: camelCase (`getUserOrders()`)

### CSS Conventions
- BEM methodology ашиглах
- CSS файлууд компонентын нэртэй адил байх
- Responsive design (mobile-first)

### TypeScript Standards
- Бүх props, state-д type зааж өгөх
- `any` type ашиглахаас зайлсхийх
- Interface болон Type alias зөв ашиглах

## Асуудал мэдээлэх

### Bug Reports
GitHub Issues дээр дараах template ашиглана уу:

```markdown
**Bug тайлбар**
Товч тайлбар...

**Reproduce хийх алхам**
1. '...' хэсэгт орно уу
2. '...' дээр дарна уу
3. Scroll down хийнэ үү
4. Алдаа харагдана

**Хүлээгдэж буй үр дүн**
Юу болох ёстой талаар...

**Бодит үр дүн**
Юу болсон талаар...

**Screenshots**
Боломжтой бол зураг хавсаргана уу

**Environment**
- OS: [e.g. Windows 10]
- Browser: [e.g. Chrome 91]
- Version: [e.g. 1.0.0]
```

### Feature Requests
```markdown
**Feature тайлбар**
Шинэ функцын тайлбар...

**Асуудал**
Одоогийн шийдэл яагаад хангалтгүй вэ?

**Санал болгож буй шийдэл**
Хэрхэн шийдэх талаар дэлгэрэнгүй...

**Нэмэлт context**
Бусад мэдээлэл...
```

## Холбоо барих

- **GitHub Issues**: Техникийн асуудал
- **Email**: info@burger-ai.mn (хэрэв байгаа бол)
- **Discord**: Burger AI Community (хэрэв байгаа бол)

Танд баярлалаа! 🍔❤️
