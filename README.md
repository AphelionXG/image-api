# 🐾 Whitekitty02 Image API

A simple static image API hosted on **GitHub Pages**.

## 🔗 API Endpoint
Once GitHub Pages is enabled, access your JSON file at:
```
https://YOUR_USERNAME.github.io/image-api/api/images.json
```

## 📦 Structure
```
image-api/
├── api/
│   └── images.json
└── index.html
```

## 🧠 Usage (Example in BotGhost)
Use a **Web Request Action**:
```
GET https://YOUR_USERNAME.github.io/image-api/api/images.json
```

Then in your embed:
```
{{random(response.images)}}
```

Your bot will send a random image each time 🎲
<!-- trigger rebuild -->
