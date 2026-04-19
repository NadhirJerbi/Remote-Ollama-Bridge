# 🚀 Remote Ollama Bridge (Colab + Cloudflare Tunnel) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1gEuYKzsMTt0zezqS7rNAJfkDIaHEa1D2?usp=sharing)
---

A lightweight notebook that turns a free **Google Colab T4 GPU** into a remotely accessible inference server using **Ollama + Cloudflare Tunnel**.

---

## 🧠 Overview

This project exposes a Colab runtime as a **temporary public API endpoint**, allowing remote access to GPU inference without local hardware.

---

## ⚙️ Stack

- 🧮 Google Colab (T4 GPU)
- 🤖 Ollama runtime
- 🌐 Cloudflare Tunnel
- 🐍 Python (Notebook-based execution)

---

## ✨ Features

- Free GPU compute (no local setup required)
- Public HTTPS API endpoint
- Quick startup (<5 minutes)
- Easy model switching via Ollama
- Ideal for temporary workloads

---

## 🚀 How It Works

1. Run notebook in Google Colab  
2. Ollama server starts on GPU runtime  
3. Cloudflare creates public tunnel  
4. You receive a live HTTPS endpoint  
5. Use it as a remote API  

---

## 🧪 Use Cases

- Testing inference without local GPU  
- Rapid API prototyping  
- Temporary compute endpoints  
- Benchmarking model performance  
- Learning distributed inference setups  

---

## 🌐 Example Output
``` https://random-name.trycloudflare.com ```

---

## ⚠️ Limitations

- Sessions are temporary (Colab timeout)
- URL changes every restart
- Requires active notebook connection
- Not intended for production use

---

## 📌 Notes

- Keep the Colab tab open to maintain the tunnel  
- Restart setup cell if connection drops  
- Use lightweight models for best performance  

---


## ⭐ Tip

If the tunnel stops, re-run the setup cell to generate a new endpoint.



---
