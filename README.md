# MOOD-MESH-
What is MoodMesh?
MoodMesh is a Bluetooth mesh messaging app that works without internet. Messages hop from device to device using BLE (Bluetooth Low Energy). The app also detects your mood using on-device AI and attaches emotional context to your messages — all privately, nothing leaves your device.

Key Features
Offline-first messaging — works without internet via BLE mesh network
On-device mood detection — TensorFlow Lite AI runs entirely on your phone
End-to-end encrypted — AES-256-GCM encryption, relay devices cannot read your messages
Privacy by design — no raw biometrics, no GPS coordinates ever leave your device
Battery aware — adaptive power modes to keep background operation viable
Multi-platform — Flutter app for iOS and Android

Architecture Overview
CLIENT LAYER         Flutter Mobile | Web | Desktop
        |  HTTP / WebSocket
API GATEWAY LAYER    REST | WebSocket | gRPC
        |  gRPC / Internal
SERVICE LAYER        Mood | Message | Mesh | Auth
        |  FFI / Native Bridge
INFRASTRUCTURE       BLE Native | Firebase | SQLite

Tech Stack
Layer
Technology

UI Framework
Flutter 3.x / Dart 3.x

State Management
flutter_bloc ^8.1

On-Device AI
TensorFlow Lite (INT8 quantised)

Serialisation
Protobuf v3

Local Storage
Hive + SQLCipher

iOS BLE
CoreBluetooth (Swift)

Android BLE
BluetoothLeGatt (Kotlin)

Encryption
AES-256-GCM + X25519 ECDH

Cloud Fallback
Firebase Realtime Database

API Gateway
Node.js / Go (TBD)


Team Roles
Role
Responsibility

Backend Developer
API Gateway, Auth Service, Sync Service

Full Stack Developer 1
Mood Service, Message Service, gRPC

Full Stack Developer 2
Firebase, WebSocket, OpenAPI specs

Frontend Developer 1
Flutter architecture, BLoC, Platform Channels

Frontend Developer 2
Mood Engine, TFLite integration, Sensor Fusion

Frontend Developer 3
Chat UI, Design System, Theme Controller


Getting Started
Prerequisites
Flutter SDK 3.x — flutter.dev/docs/get-started/install
Git — git-scm.com
VS Code + Flutter extension — code.visualstudio.com
Android Studio (for emulator)
Xcode (macOS only, for iOS)

Setup Commands
git clone https://github.com/YOUR_ORG/moodmesh.git
cd moodmesh
flutter doctor
flutter pub get
flutter run

Branch Strategy
Branch
Purpose

main
Protected. Working code only. No direct pushes.

dev
Everyone merges here via Pull Request

feature/your-name-task
Your personal working branch


Rules
NEVER push directly to main
Always create a feature/your-name-task branch
Submit a Pull Request to dev when your feature is ready
At least one team member must review before merging

Implementation Phases
Phase
Focus
Duration

Phase 1
Foundation — Flutter scaffold, TFLite, BLoC setup
Weeks 1-4

Phase 2
Context & Routing — Sensor fusion, MRE, offline/online arbiter
Weeks 5-8

Phase 3
Bluetooth Mesh Layer — Native BLE, GATT, Dijkstra routing
Weeks 9-16

Phase 4
Security & Polish — Audit, battery optimisation, performance
Weeks 17-20

Phase 5
Advanced Features — Group messaging, CRDT sync, cloud bridge
Weeks 21-24


Security
All message payloads encrypted with AES-256-GCM
Keys stored in iOS Secure Enclave / Android Keystore
Ephemeral peer IDs rotate every 15 minutes
Key exchange via X25519 ECDH
Relay nodes CANNOT decrypt message payloads

Privacy Principles
All AI inference runs on-device — no data sent to servers
Raw GPS coordinates are never stored — only venue type (home/office/gym/transit)
Calendar integration reads busy/free blocks only — no event titles
No raw biometric data ever leaves the device boundary

Contributing
Pick your assigned task from the project board
Create your branch:  git checkout -b feature/your-name-task
Commit your changes:  git commit -m "feat: description of change"
Push to GitHub:  git push origin feature/your-name-task
Open a Pull Request to dev

Communication — Discord Channels
Channel
Purpose

#general
Announcements and general chat

#backend
Backend, API Gateway, services

#frontend
Flutter, UI, BLoC, TFLite

#ble-mesh
Bluetooth mesh, native iOS/Android

#bugs
Bug reports and fixes

#daily-standup
Daily progress updates


MoodMesh Project Bateer  |  Version 1.0  |  April 2026  |  CONFIDENTIAL
