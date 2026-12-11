---
app: designer-studio
title: Designer Studio
version: '0.1.8'
summary: Create images from a brief, track live generation progress, compare versions, and refine selected images in chat.
needs:
  connections: []
  requires:
    contracts:
      app-screens: [1]
  capabilities:
    image:
      schema: 1
      capability: media.generate
      version: 1
      action: generate_image
      resource_kind: connection_account
      effect: draft
listing:
  tagline: Create images from a brief.
  icon: assets/designer-studio.svg
  category: marketing
  tags:
    - design
    - image
  publisher:
    name: Cadence
  about: Designer Studio creates one image per creative brief using your connected image provider. Before any paid generation, Cadence shows the model and price for your approval. Results appear in the Design Library with live generation progress, previews, original downloads, and source-to-result version comparisons. Selecting an image lets workspace owners attach it to chat for reference edits. Video is not supported.
  can:
    - Create one image from a creative brief using your connected image provider
    - Track live generation progress and browse drafts or published library assets
    - Preview, download originals, compare versions, and attach images to chat
  screenshots: []
  setup:
    - slot: image
      label: Image generation
      help: Makes one image per run using your connected provider.
  access_notes:
    image: Makes one image per run using only the model, count, and destination you approved.
  i18n:
    zh-HK:
      title: 設計工作室
      tagline: 根據創意簡報生成圖像。
      summary: 根據創意簡報建立圖像，追蹤即時生成進度、比對原圖與成品版本，並在對話中精修所選圖像。
      about: 設計工作室透過已連接的圖像服務，為每份創意簡報生成一張圖像。在任何付費生成前，Cadence 都會先顯示模型與費用並請您核准。成品會顯示即時生成進度並儲存於設計圖庫，支援預覽、原圖下載及原圖與成品版本比對。選取圖庫圖像即可將其附加到對話進行參考編輯；工作區成員亦可檢視與下載已發佈至圖庫的項目。暫不支援影片。
      can:
        - 連接圖像服務後，根據一份創意簡報生成一張圖像
        - 即時追蹤生成進度，在設計圖庫瀏覽草稿與已發佈項目
        - 預覽與下載原圖、比對版本變化，並將所選圖像附加至對話
      access_notes:
        image: 每次執行僅生成一張圖像，並嚴格按您核准的模型、數量及儲存位置運作。
    zh-TW:
      title: 設計工作室
      tagline: 依創意簡報建立圖像。
      summary: 依創意簡報建立圖像，追蹤即時生成進度、比對原圖與成品版本，並在對話中精修所選圖像。
      about: 設計工作室透過已連接的圖像服務，為每份創意簡報建立一張圖像。任何付費生成前，Cadence 都會先顯示模型與費用並請您核准。成品會顯示即時進度並儲存於設計圖庫，提供預覽、原始檔下載與來源版本比對。選取圖庫圖像即可將其附加到對話進行參考編輯；工作區成員可檢視與下載已發布至圖庫的項目。不支援影片。
      can:
        - 連接圖像服務後，依一份創意簡報建立一張圖像
        - 即時追蹤生成進度，在設計圖庫瀏覽草稿與已發布項目
        - 預覽與下載原始檔、比對版本變化，並將所選圖像附加至對話
      access_notes:
        image: 每次執行僅建立一張圖像，並嚴格依您核准的模型、數量與儲存位置運作。
---

# Designer Studio

Write one creative brief to create an image. Select any image in the Design
Library and click **Refine in chat** on its detail drawer to attach that exact
image to the workspace conversation; the app does not send a message, approve
an action or start generation.

## Assistant operation

1. Use only the image attached to this assigned turn. The native reference pins
   its asset ID, revision and original SHA-256; labels, free-form IDs, paths and
   URLs are not authority. Never borrow browser/session/action tokens.
2. Inspect the native image content before making visual claims. If the selected
   runtime cannot process images, say so and stop; do not infer appearance from
   metadata or switch providers/models. A text-only model is not image inspection.
3. Discover and prepare `media.refine.prepare` with the exact attached
   `asset_id`, `revision`, `sha256` (PNG, JPEG, or WebP) and the user's
   `instructions` (up to 2000 characters). Ask for the intended change when the
   message is ambiguous. No separate source-facts form or fabricated facts are
   needed.
4. Preparation is not approval. Only the host may show and freeze the source,
   supported model, exact input, current quote and maximum, and only the person
   may approve the paid action. Never pass a forged confirmation field.
5. Report the native operation outcome, not an assumed save. Do not resubmit an
   uncertain paid operation under a new key. The refreshed Library is the truth
   for retained result B and its source A lineage; A is unchanged.

## Compatibility and status

The frame requires `cadence-kit/1`, `screen.v2`, `screen-media.v1` and
`screen-surfaces.v1` (with in-frame drawer fallback). Catalog reads, publishing,
image generation and original downloads retain their separate host-advertised
permissions. Workspace members with `media.read` may browse, preview and
download published library assets in view-only mode without write or paid
generation controls. Previews require `media_previews: 1`; chat attachment
requires `media_chat_references: 1` and `media.chat.attach`. Text-to-video and
image-to-video remain out of scope (AOS-213). No external publication occurs.
