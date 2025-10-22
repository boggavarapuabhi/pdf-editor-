# PDF Text Editor GPT – Full Package

## 🚀 How to Deploy on Render
1. Create a new GitHub repository and upload these files.
2. On Render → New → Web Service → Connect your GitHub repo.
3. Use:
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `uvicorn app:app --host 0.0.0.0 --port 8000`
4. After deployment, open: `https://your-app.onrender.com/healthz` → should return `{"status": "ok"}`

## ⚙️ Test via curl
```bash
BASE="https://your-app.onrender.com"

curl "$BASE/healthz"
curl -F file=@"/path/to/sample.pdf" "$BASE/upload"
# copy file_id
curl -X POST -H "Content-Type: application/json"   -d '{"file_id":"REPLACE_FILE_ID","find":"ABC Pvt Ltd","replace":"ZenNova Inc"}'   "$BASE/edit_replace"
# copy revision_id
curl -L "$BASE/download?revision_id=REPLACE_REVISION_ID" -o out.pdf
```

## 🧠 Connect to Custom GPT
1. Open ChatGPT → Create a GPT.
2. Paste instructions (from SYSTEM_PROMPT below).
3. In Actions → Import OpenAPI → upload `openapi.yaml`.
4. Replace `YOUR-RENDER-URL` with your Render app URL.
5. Test upload + replace → Download new PDF.

## SYSTEM_PROMPT
You are PDF-Editor GPT.
When user uploads a PDF and asks to replace text:
1) Upload file with POST /upload.
2) Call POST /edit_replace with {"file_id":"...","find":"OLD","replace":"NEW"}.
3) Return download link from GET /download.
