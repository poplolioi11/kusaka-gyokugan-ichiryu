# 日下玉眼一流（RB00002091） / Kusaka gyokugan ichiryū: Transcription Dataset

京都大學附屬圖書館富士川文庫藏一冊和裝小本寫本，館題「日下玉眼一流」。底本索書號 ク/3，登錄號 184449。 [館目](https://rmda.kulib.kyoto-u.ac.jp/item/rb00002091) · [館藏 IIIF](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00002091/manifest.json)

《日下玉眼一流》是京都大學富士川文庫所藏的日本眼科寫本（RB00002091），館目著錄朝倉信明著。原件包含傳承文字、眼方及帶短註的眼圖與器具圖。抄記載文政三年（1820）。這份寫本可供研究江戶時期眼科知識如何透過文字、圖形與圖說傳授。本資料集對應館方 16 幅書影，其中 5 幅有正文，提供 JSON、TXT、TEI 和逐項校讀紀錄。眼圖、器具圖及裝幀紙墨書各保留官圖定位。此版為 AI 校讀稿，原逐項校讀保留 182 項未解。人工全文二校待完成。

Kusaka gyokugan ichiryū is a Japanese ophthalmology manuscript in the Fujikawa Collection at Kyoto University (RB00002091), catalogued under the author 朝倉信明. It contains a transmission account, historical formulas, and labelled drawings of eyes and instruments. The colophon records Bunsei 3 (1820). The manuscript offers evidence for studying how ophthalmic knowledge was transmitted through text, images, and captions in Edo-period Japan. The dataset maps to 16 official images, including 5 images bearing the main text, and provides JSON, TXT, TEI, and an item-level review ledger. Eye drawings, instrument drawings, and writing on binding papers retain their separate locations in the official images. The AI-reviewed edition records 182 unresolved comparison items in the primary review. Full human collation is outstanding.

館目著錄朝倉信明著，抄者未詳。第 11 幅左面抄記載文政三年（1820）三月。館方 2017 年數位化，原作成稿及個別附圖繪年未詳。

The catalogue attributes the work to 朝倉信明. The copyist is unidentified. The colophon on the left of image 11 records the third month of Bunsei 3 (1820). The library digitized the manuscript in fiscal year 2017. The dates of composition and of the individual drawings are unknown.

抄記另述「塩浦氏秘本」。已查公開來源未定位該傳抄來源的獨立可取底本，也未見本件另一抄刊本、另行影印、翻刻或完整文字。日本國立國會圖書館的對應書目連回同一京都底本。 [NDL 書目](https://ndlsearch.ndl.go.jp/books/R100000105-I000011627)

The colophon refers to a privately transmitted exemplar associated with 塩浦氏. The sources searched did not identify an accessible independent witness of that exemplar, or another manuscript, facsimile, printed transcription, or complete machine-readable text of this work. The corresponding National Diet Library entry links to this Kyoto witness.

[p004 左面內題與右面裝幀紙](https://rmda.kulib.kyoto-u.ac.jp/iiif/3/RB00002091%2FRB00002091_00004_0.ptif/full/2000,/0/default.jpg) · [p005 左面傳承文字](https://rmda.kulib.kyoto-u.ac.jp/iiif/3/RB00002091%2FRB00002091_00005_0.ptif/full/2000,/0/default.jpg) · [p006 兩面眼圖與小字](https://rmda.kulib.kyoto-u.ac.jp/iiif/3/RB00002091%2FRB00002091_00006_0.ptif/full/2000,/0/default.jpg) · [p007 兩面方文](https://rmda.kulib.kyoto-u.ac.jp/iiif/3/RB00002091%2FRB00002091_00007_0.ptif/full/2000,/0/default.jpg) · [p011 左面紀年抄記](https://rmda.kulib.kyoto-u.ac.jp/iiif/3/RB00002091%2FRB00002091_00011_0.ptif/full/2000,/0/default.jpg) · [p012 兩面器具圖](https://rmda.kulib.kyoto-u.ac.jp/iiif/3/RB00002091%2FRB00002091_00012_0.ptif/full/2000,/0/default.jpg) · [p013 右面器具圖續頁](https://rmda.kulib.kyoto-u.ac.jp/iiif/3/RB00002091%2FRB00002091_00013_0.ptif/full/2000,/0/default.jpg) · [p015 左面裝幀紙異向墨書](https://rmda.kulib.kyoto-u.ac.jp/iiif/3/RB00002091%2FRB00002091_00015_0.ptif/full/2000,/0/default.jpg)

## 資料與校讀

- `data/document.json` 保留歷史文字、原圖定位、疑讀及缺口。
- `data/text.txt`、`data/text.tei.xml` 及 sidecar 提供全文與逐文字單位對應。
- `data/review.json` 保留逐項校讀、未解 ID 及修訂採用狀態。
- `data/manifest.json` 與 `PACKAGE-SHA256SUMS.txt` 記錄固定發行檔案的雜湊。

16 幅官圖中，第 7–11 幅有正文，涵蓋 10 面。另保留第 6 幅兩面眼圖及第 12 幅兩面、第 13 幅右面的器具圖定位，共 5 個圖面。第 4 幅右面與第 15 幅左面的異向裝幀紙墨書各自定位。第 5 幅左面的傳承與署名、第 11 幅左面的抄記也與正文分層。

Images 7 through 11 contain the main text on 10 page surfaces. The dataset locates five illustrated surfaces: both sides of image 6 for eye diagrams, and both sides of image 12 and the right side of image 13 for instrument drawings. The differently oriented writing on the right of image 4 and the left of image 15 is located separately as binding-paper material. The transmission and attribution on the left of image 5 and the colophon on the left of image 11 are distinguished from the main text.

初錄與第二路讀稿各以同一批固定原圖為據。Claude 完成第 1–16 幅初錄與第 1–16 幅第二路讀稿。Claude 依原圖覆核 555 項比對。全冊共有 555 項比對，採用 5 項有原圖依據的修訂，最終保留 182 項未解。另有 19 項未套用的替代讀法，保存在逐項紀錄。JSON、TXT 和 TEI 的逐欄內容通過程式回讀，TEI 通過 P5 4.12.0 Relax NG 驗證。人工全文二校、專家審定與準確率量測尚待進行。

The two independent readings used the same fixed source images. Claude produced the first reading for images 1–16 and the second reading for images 1–16. Claude reviewed 555 comparison items against the images. The ledger records 555 comparison items, 5 corrections supported by the images, and 182 remaining unresolved items. The ledger retains 19 alternate readings without applying them. Automated checks confirmed column-by-column agreement across JSON, TXT, and TEI. The TEI passed P5 4.12.0 Relax NG validation. Full human collation, expert assessment, and accuracy measurement are outstanding.

## 權利與引用

歷史原文、館藏影像、新增說明與資料編排依各自的權利條件處理。書影請由京都大學來源連結取用。 [權利說明](LICENSE.md)

曲宸宇（Chu, Chen-Yu）。2026。日下玉眼一流（RB00002091） / Kusaka gyokugan ichiryū: Transcription Dataset。v0.1.0。資料集。 [固定發行](https://github.com/poplolioi11/kusaka-gyokugan-ichiryu/releases/tag/v0.1.0) · [ORCID](https://orcid.org/0009-0003-9738-6914)
