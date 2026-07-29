# AIプロンプトフォーマッター

LLM（Ollama / Gemini API）を活用したプロンプト清書とコンテンツ生成を一括で行うアプリケーションです。

---

## 1. システム概要
本システムは、ローカルLLM（Ollama: Llama 3）によるプロンプトの構造化と、Gemini APIによるコンテンツ生成を組み合わせたハイブリッド型のWebシステムです。

---

## 2. 開発環境・動作条件
- **Python**: 3.10 以上
- **主なライブラリ**: FastAPI / Streamlit / requests 等
- **外部サービス・LLM**:
  - Ollama (Llama 3)
  - Gemini API

---

## 3. セットアップ・起動手順
お手元で動作確認をしていただく際の実行手順です。

### ① パッケージのインストール
ターミナルで以下を実行し、必要なライブラリをインストールします。
```
pip install -r requirements.txt
```

### ② 環境変数の設定
プロジェクト直下に .env ファイルを作成し、APIキーを設定します（.env.example をご参照ください）。
```
GEMINI_API_KEY=your_api_key
```
### ③ Ollama（ローカルLLM）の起動
別のターミナルを開き、Ollamaを起動してモデルを準備します。
```
ollama run llama3
```


### ④ バックエンド（FastAPI）の起動
```
uvicorn main:app --reload
```

### ⑤ フロントエンド（Streamlit）の起動
別のターミナルを開き、以下を実行します。
```
streamlit run app_ui.py
```
