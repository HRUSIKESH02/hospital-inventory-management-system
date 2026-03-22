# Deploy Guide (Render)

## 1) One-time setup
1. Project ko GitHub pe push karo.
2. Render dashboard me `New +` -> `Blueprint` select karo.
3. GitHub repo choose karo jisme `render.yaml` hai.
4. Render preview me web service dikhegi:
   - Build: `pip install -r requirements.txt`
   - Start: `gunicorn --bind 0.0.0.0:$PORT app:app`
5. `Apply` click karo.

## 2) Environment variables
`render.yaml` already set karta hai:
- `SECRET_KEY` auto-generate
- `DATABASE_PATH=/tmp/database.db`

## 3) Important note (free plan)
- App deploy ho jayegi, but `/tmp/database.db` persistent nahi hoti.
- Restart/deploy ke baad data reset ho sakta hai.

## 4) Local run (quick check)
```powershell
pip install -r requirements.txt
python app.py
```
