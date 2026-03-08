## ▶️ Setup + Run Instructions (OpenClaw + Ollama + Kakashi Agent)

---

## 1️⃣ Install Ollama

https://ollama.com/download

Verify:

```bash
ollama --version
```

---

## 2️⃣ Install OpenClaw

### Using npm (recommended)

```bash
npm install -g @openclaw/cli
```

Verify:

```bash
openclaw --version
```

---

## 3️⃣ Pull the Model

```bash
ollama pull llama3.2:1b
```

Verify:

```bash
ollama list
```

---

## 4️⃣ Start Ollama

```bash
ollama serve
```

Keep this terminal running.

---

## 5️⃣ Run Kakashi Agent

From project root:

```bash
openclaw agent --local --agent kakashi --message "Introduce yourself"
```
