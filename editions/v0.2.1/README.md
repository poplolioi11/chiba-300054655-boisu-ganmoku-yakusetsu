# 《勃乙斯眼目譯說》（日本寫本，千葉大學附屬圖書館亥鼻分館，國書 300054655） / Boisu ganmoku yakusetsu — A Japanese Manuscript on the Eye in the Dutch Studies Tradition

**0.2.1 定點補校**　[補校表](ERRATA.md)　·　[逐項紀錄](errata.json)　·　[前版](https://doi.org/10.5281/zenodo.25651227)

本版由 AI 參照原圖補校 2 處。前版裁定保留在原校訂紀錄，請併讀補校表。未經真人全文複核。

This release updates the locations listed in the errata after targeted AI image review. The previous review history is preserved. No human verification has been performed.

《勃乙斯眼目譯說》是日本蘭學傳統中的眼科譯稿，千葉大學亥鼻分館藏寫本未標明抄年。卷首從眼球外層寫起，把白眼、角膜與剛膜等名稱放在形狀和位置的描述中。卷末另列淚管、淚孔與淚囊等名目。漢字、片假名和細字補註並見，可用來研究西洋眼部解剖詞彙如何進入日本醫書。

一冊 36 幅均可定位原圖，提供逐欄本、閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份 AI 讀稿回圖後另作定點補校，未經人工審定。疑讀另標，未經人工全文校訂。

Boisu ganmoku yakusetsu is an undated Japanese manuscript on the eye at Chiba University. It belongs to the tradition of Dutch studies (rangaku). The opening distinguishes the outer layers of the eye, including the cornea and sclera. Near the end the text names structures of the lacrimal apparatus. Readers can compare kanji, katakana and small annotations to study the translation of anatomical vocabulary into Japanese.

All 36 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.1** · [本版下載](https://github.com/poplolioi11/chiba-300054655-boisu-ganmoku-yakusetsu/releases/tag/v0.2.1) · [書誌](https://kokusho.nijl.ac.jp/biblio/300054655) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300054655/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300054655-boisu-ganmoku-yakusetsu)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

全冊 36 幅。003 左題「勃乙斯第八巻眼目譯説」。005 左另起「窮理問答巻之三第十五章」「眼目内景及視物論」。012 左題「泰西眼科全書」「近視眼」，016 左見「遠視眼」。030 起〈眼目總論〉，原題作「眼目総論」。035 右以「勃乙斯終リ」收尾。

The 36 frames include the opening title in 003 and chapter 15 of volume three of 窮理問答 in 005. 泰西眼科全書 and 近視眼 begin in 012. 遠視眼 begins in 016, followed by 眼目総論 in 030. The closing line is in 035.

先讀右面，再讀左面，各面由右至左。011 左有上下兩幅墨線圖。014、015、016 的右面橫圖題由右向左讀，各編為 R03。圖中標字和書眉見[逐幅註](frames.tsv)及 book.json 各幅的 note 欄，兩版均保留。可對讀 008 兩面眉批、013 右眉、034 左眉與 029R02 的交叉圖標字。圖文位置另見[版面索引](regions.tsv)。

Read the right side first, then the left. Columns run from right to left. Two diagrams appear one above the other on the left of 011. The horizontal captions on the right in 014–016 each have the ID R03. Consult the frame notes for diagram labels and marginal writing, including both margins in 008, the right margin in 013 and the left margin in 034. The crossed labels in 029 also appear in 029R02.

〖 〗為暫讀，□ 為未辨。逐欄本以〔 〕標小字及旁訓。閱讀本略去一般假名小訓，保留正文假名、重文、合文（ヿ、𪜈）、句讀、整欄小註和雙行夾註。保留的小註用圓括號，｜隔開左右小行。 版面共 584 個實體欄位。016L03 與 016L04 同在一欄，正文與下方小註分錄，小註續至 016L05。逐欄本共有 585 個轉錄單位。閱讀本收有字的 003–035，共 33 幅、585 個轉錄單位。PDF 頁首連至原圖，頁邊標原編號，長欄分行。小訓與夾註的區分屬編輯判讀，請對讀逐欄本與原圖。

The 584 physical positions yield 585 transcription units because 016L03 and 016L04 separate the text and the note below it within a single column. The note continues in 016L05. The reading edition covers 33 frames with text, 003–035. Its PDF links each page to the scan and prints each unit ID in the margin. Small kana glosses are generally omitted. The main text retains kana and ligatures. Parentheses enclose retained notes, including entire columns of small text and paired notes. The sign ｜ separates subcolumns. The signs 〖 〗 mark tentative readings and □ marks an unread character.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 77 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。
- Small-text offsets include the brackets and count Unicode code points from zero with an exclusive end. Nested notes have greater depth. Column positions do not specify individual glyph coordinates.

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 92 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 86 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the source image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。對讀[初錄版](https://github.com/poplolioi11/chiba-300054655-boisu-ganmoku-yakusetsu/tree/v0.1.0)。 The review log records editorial decisions, including unchanged and unresolved readings.
- JSON and TSV retain the marked columns. TEI XML was parsed and checked against them without a formal TEI schema validation. The uncertainty index counts marked spans from offset zero within each column. Frame notes may overlap with those spans. Neither count measures errors.

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。依直欄保留原有漢字、假名、合文和可辨的小字。書眉、印記與透字另記於逐幅註，以原圖核查細字位置。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. Transcription follows the manuscript columns and retains kanji, kana, ligatures and legible small writing. Frame notes distinguish marginal writing, seals and show-through. Consult the scans for exact placement.</p>

## Notes

<p>千葉大學附屬圖書館亥鼻分館藏，60641，DIG-CBUL-10255。國書資料庫題「勃乙斯／（眼目訳説）」。第 003 幅開頭有「第八巻」字樣，轉錄範圍為館方這一冊。第 034 幅書眉另有小字。未附館方影像。</p><p>Chiba University Library, Inohana Branch, 60641, DIG-CBUL-10255. Source DOI 10.20730/300054655. The NIJL title is 勃乙斯／（眼目訳説）. The opening refers to volume eight (003). Coverage is confined to this manuscript. Frame 034 has small writing in the upper margin. Library images are excluded.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu，GitHub [poplolioi11](https://github.com/poplolioi11)）整理。Chu, Chen-Yu (2026). *《勃乙斯眼目譯說》（日本寫本，千葉大學附屬圖書館亥鼻分館，國書 300054655） / Boisu ganmoku yakusetsu — A Japanese Manuscript on the Eye in the Dutch Studies Tradition*. v0.2.1. GitHub. https://github.com/poplolioi11/chiba-300054655-boisu-ganmoku-yakusetsu/releases/tag/v0.2.1

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300054655-boisu-ganmoku-yakusetsu/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version URL and column ID to report a correction. See [rights](LICENSE.md).
