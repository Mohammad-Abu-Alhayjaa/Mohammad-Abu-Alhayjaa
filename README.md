<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:02569B,100:13B9FD&height=210&section=header&text=Mohammad%20Abu-Alhayjaa&fontSize=44&fontColor=ffffff&fontAlignY=32&desc=Flutter%20Developer%20%7C%20Dart%20%7C%20Mobile%20App%20Development%20%7C%20Amman%2C%20Jordan&descAlignY=58" width="100%" alt="Mohammad Abu-Alhayjaa"/>
</div>

<p align="center">
  <a href="https://github.com/Mohammad-Abu-Alhayjaa">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&duration=2800&pause=800&color=02569B&center=true&vCenter=true&width=640&lines=Building+cross-platform+mobile+apps+with+Flutter;15%2B+Flutter+applications+built+with+Dart;Provider+%7C+GetX+%7C+Firebase+%7C+Supabase;Figma+UI+%E2%86%92+Pixel-perfect+Flutter+code" alt="Flutter Developer"/>
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter_Developer-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter Developer"/>
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart"/>
  <img src="https://img.shields.io/badge/Android_%2B_iOS-3DDC84?style=for-the-badge&logo=android&logoColor=black" alt="Android and iOS"/>
  <img src="https://img.shields.io/badge/Open_to_Work-238636?style=for-the-badge" alt="Open to Work"/>
</p>

## 👋 About Me

Software Engineer and **Mobile App Developer** specializing in **Flutter, Dart & Java** — experienced in building front-end interfaces, integrating APIs, and developing responsive, high-performance cross-platform applications (Android & iOS) with clean, maintainable code following modern best practices.

- 🎓 **International High Diploma in Software Engineering** — Luminus Technical University College (2023–2025), GPA: 3.0/4.0
- 💼 **Flutter Mobile Application Development Trainee** — DigiSkills & Ministry of Digital Economy (Jul–Nov 2025)
- 📱 Developed over **15 Flutter applications** using Firebase and modern UI/UX design principles
- 🗺️ Integrated **Google Maps API** and implemented responsive, performance-optimized UI
- 🌐 Also build web applications with **React.js, JavaScript & PHP**
- 🤝 Team player with a passion for solving technical problems and creating smart solutions that meet user needs

**What I do best:**

- 📱 Cross-platform mobile apps with **Flutter & Dart**
- 🧱 Clean / MVC architecture and scalable state management (**Provider, GetX**)
- 🔌 REST API, **Firebase & Supabase** integrations (Auth, Database, Storage)
- 🎨 Full UI design in Figma → pixel-perfect Flutter implementation
- 🌍 Multi-language localization and persistent user preferences
- ⚡ Performance-optimized, responsive user experiences

### 📱 How I build apps — `main.dart`

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';

void main() {
  runApp(
    MultiProvider(
      providers: [
        ChangeNotifierProvider(create: (_) => AuthProvider()),
        ChangeNotifierProvider(create: (_) => ProductProvider()),
      ],
      child: const MyApp(),
    ),
  );
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'Built with Flutter',
      theme: ThemeData(useMaterial3: true),
      home: const HomePage(),
    );
  }
}
```

## 🌐 Connect With Me

<p align="left">
  <a href="https://linkedin.com/in/mohammad-abu-alhayjaa" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:mohammad.ahmad.abualhayjaa@gmail.com" target="_blank">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  <a href="https://github.com/Mohammad-Abu-Alhayjaa" target="_blank">
    <img src="https://img.shields.io/badge/GitHub-121011?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
</p>

## 💻 Tech Stack

**Mobile Development — Primary Stack**

<p>
  <img src="https://skillicons.dev/icons?i=flutter,dart,firebase,supabase,figma,git,github&theme=light&perline=7" alt="Flutter Mobile Stack"/>
</p>

**Also Experienced With**

<p>
  <img src="https://skillicons.dev/icons?i=java,react,js,php,html,css,nodejs&theme=light&perline=7" alt="Java React JavaScript PHP"/>
</p>

```text
Mobile            Flutter · Dart · Android & iOS
State Management  Provider · GetX
Backend           Firebase (Auth · Firestore · Storage) · Supabase (Auth · Database · Storage)
APIs              REST APIs (DummyJSON) · Google Maps API · Geolocator
Architecture      Clean Architecture · MVC · OOP
Design            Figma · UI/UX Principles · Localization
Web (also)        React.js · JavaScript · PHP · Node.js · HTML · CSS
Concepts          Algorithms & Data Structures · Problem Solving
Tools             Git · GitHub · Figma
Soft Skills       Teamwork · Time Management · Problem Solving
```

## 🚀 Featured Projects

### 🐾 PetJo — Pet Adoption App

A complete Flutter app for adopting pets, with secure accounts and location-based discovery.

- Integrated **Supabase Authentication, Database & Storage** for secure user accounts, pet listings, and image management
- Implemented **Geolocator and Google Maps** to display pet locations and help users find nearby pets
- Designed the full UI in **Figma** and implemented it in Flutter for a clean, consistent user experience
- Features: login & registration · pet posting/editing with images · location display · WhatsApp contact for adoption
- **Tools:** `Flutter` `Dart` `Supabase` `Provider` `Google Maps API` `Geolocator` `MVC` `Figma`

### 🛒 QuickShop — E-Commerce App

A fully functional e-commerce mobile app built with Flutter and MVC architecture.

- Dynamic product data via **DummyJSON REST API** with **Provider** state management
- **Multi-language localization** and persistent user preferences via **Shared Preferences**
- Firebase Authentication and Firestore for user data, focused on clean code and seamless interaction
- **Tools:** `Flutter` `Dart` `Provider` `REST API` `Localization` `Firebase Auth & Firestore` `MVC`
- 🔗 [View on GitHub](https://github.com/Flutter-Project-by-Mohammad-Abu-Alhijaa/QuickShop)

### 📱 More Mobile Apps

| Project | Description |
| :--- | :--- |
| 💡 [**IdeaVault**](https://github.com/Flutter-Project-by-Mohammad-Abu-Alhijaa/IdeaVault) | App for saving and organizing ideas |
| 🌦️ [**AtmosScan**](https://github.com/Flutter-Project-by-Mohammad-Abu-Alhijaa/AtmosScan) | Weather application |
| 🛍️ [**Shop_Market**](https://github.com/Mohammad-Abu-Alhayjaa/Shop_Market) | Flutter shopping app |

## 💼 Experience & Education

### Flutter Mobile Application Development Trainee
**DigiSkills & Ministry of Digital Economy** — *in cooperation with Luminus Technical University College*
`Jul 2025 – Nov 2025`

- Completed an intensive training program focused on Flutter and Dart for mobile application development
- Built production-level applications using Flutter, Dart, Firebase, and GetX state management
- Integrated Google Maps API and implemented responsive, performance-optimized UI
- Developed over **15 Flutter applications** utilizing Firebase and modern UI/UX design principles
- Emphasized clean architecture, scalable state management, and UI/UX best practices following Flutter's latest stable guidelines

### International High Diploma in Software Engineering
**Luminus Technical University College**
`March 2023 – May 2025`

- Graduated with a grade of **Very Good — GPA: 3.0/4.0**

### 📜 Courses & Certifications

- **Front-End Web Development Course** — HTUx, Al Hussein Technical University · `Jan 2025 – Jun 2025`
- **Front-End Development with React.js and JavaScript** — Luminus Technical · `Sep 2023 – Oct 2023`
- **Cyber Warriors** — National Cyber Security Center of Jordan · `Jun 2024` (40 hours: CTF, network security, cryptography, ethical hacking)
- **Arduino Workshop** — Luminus Technical University College · `Mar 2024`
- **Metaverse Platforms Seminar** · `Dec 2024`

## 📊 GitHub Stats

<div align="center">
  <img height="180em" src="https://github-readme-stats.vercel.app/api?username=Mohammad-Abu-Alhayjaa&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true" alt="GitHub Stats"/>
  <img height="180em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Mohammad-Abu-Alhayjaa&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true&layout=compact" alt="Top Languages"/>
</div>

<div align="center">
  <img src="https://nirzak-streak-stats.vercel.app/?user=Mohammad-Abu-Alhayjaa&theme=tokyonight&hide_border=true" alt="GitHub Streak"/>
</div>

## 🗣️ Languages

| Language | Level |
| :--- | :--- |
| 🇯🇴 Arabic | Native |
| 🇬🇧 English | Proficient (Reading, Writing & Speaking) |

---

<p align="center">
  <i>"Clean code isn't written by accident — it's built with discipline."</i>
</p>

<div align="center">
  <img src="https://visitcount.itsvg.in/api?id=Mohammad-Abu-Alhayjaa&icon=6&color=0" alt="Visit Count"/>
</div>
