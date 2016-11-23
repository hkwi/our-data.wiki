簡単そうでうまくできていないこと
- 自治体の一覧（解決済）
   - 総務省自治体コードから作れる
- 幼稚園・保育園・こども園の一覧
- 日本の祝日を取得する方法
   - 公式は[内閣府](http://www.data.go.jp/data/dataset/cao_20160323_0068) ただし過去分がない
   - wikipedia / dbpedia もあまり当てにならない

技術要素
- 住所の表現
  - 共通基盤語彙 `ic`
  - `dcterms:Location`
  - vCard ADR
  - `http://schema.org/address`
- 日時の表現
  - RSS
  - iCalendar
  - DCMI
    - `dc:`, `dcterms`
    - DCMI-Period