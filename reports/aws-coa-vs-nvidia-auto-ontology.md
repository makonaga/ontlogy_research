# AWS Context Ontology Accelerator と NVIDIA Auto Ontology の関係調査

調査日: 2026-11-29

| 対象 | 調査したコミット |
| --- | --- |
| [aws/context-ontology-accelerator](https://github.com/aws/context-ontology-accelerator)（以下 COA） | `5dd33d7`（2026-11-19、`VERSION` 0.3.11） |
| [NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology)（以下 NAO） | `6725131`（2026-11-29、最新タグ v1.3.0） |
| [apache/ossie](https://github.com/apache/ossie)（交換規格） | `4d70c2a`（2026-11-28） |
| [apache/ossie-converters](https://github.com/apache/ossie-converters) | `ad1905e`（2026-11-27） |

---

## 1. 結論

**両者は中核機能が重なっているため、同じ役割に両方を置くと競合（二重管理）になる。一方で、設計思想と得意領域ははっきり違うので、役割やデータ領域を分ければ補完し合える。共存はできる。ただし、現時点では両者を直接つなぐ公式の連携手段はない。**

- **重なる部分（競合）**: 構造化DBのメタデータからLLMでオントロジー（意味層）を自動生成し、人がレビュー・承認して、自然言語→SQLで回答し、MCPでエージェントに提供する。この流れは両者とも同じ。
- **違う部分（補完）**
  - COA: 「AWS上の統制されたナレッジ基盤」。OWL 2による形式オントロジー、推論、SPARQL/仮想ナレッジグラフ、非構造化文書のGraphRAG、Lake FormationやCedarによるガバナンスを持つ。
  - NAO: 「クラウド非依存で、構造化データ分析の精度を重視した自動オントロジー生成器と回答エージェント」。データで裏付けを取るFK推論、クエリ履歴からの指標抽出、text-to-SQLベンチマークで上位、Ossieでのポータビリティを持つ。
- **相互運用の実態**: 両者とも同じ系譜の交換規格「OSI / Apache Ossie」に対応していると明記している。しかし、COAは改名前の**OSI v1.0に固定**され、NAOは**現行のOssie 0.3.0.dev0**を前提にしている。その間に破壊的変更があるため、**互いのエクスポートファイルはそのままでは読み込めない**（§5、コードで確認）。

---

## 2. 概要比較

| 観点 | COA（AWS） | NAO（NVIDIA） |
| --- | --- | --- |
| 位置づけ | AWS向けのセマンティック・コンテキスト層（プラットフォーム） | エンタープライズのメタデータからオントロジーを自動構築するオープンライブラリ。README上で「顧客が既に持つセマンティックモデルを補完する」と自らを位置づけている |
| ワークフロー | Scan → Model → Metrics → Serve | Generate（ingest → compile → certify） → Answer |
| オントロジーの表現 | **OWL 2 / Turtle**、R2RMLマッピング、Neptuneに格納（名前空間ごとの名前付きグラフ） | Term / Column attribute / SQL attribute / Semantic FK を **Postgres + pgvector** に格納（OWLではない実務的な意味層） |
| 推論・グラフ | HermiT / ELK による推論、Ontop による VKG（SPARQL→SQL）、openCypher のレキシカルグラフ | 形式的推論・SPARQLはなし。JOINパスの探索が中心 |
| 外部オントロジー | FIBO や Schema.org などへのグラウンディング（`rdfs:subClassOf` / `skos:*Match`）、Turtle / RDF/XML / OWL/XML / JSON-LD のアップロード | Ossie YAML（セマンティックモデル + オントロジー + マッピング）のインポート/エクスポート |
| 非構造化データ | **あり**（PDF/Word/MD/TXT → Textract/Unstructured → GraphRAG → Neptune + OpenSearch） | **なし**（構造化DBのみ） |
| 回答方式 | 3層: Tier1 = 統制メトリクス（LLMなし）、Tier2 = NL→SQL / NL→SPARQL、Tier3 = ベクトル + グラフ + LLM合成 | ReAct型 text-to-SQL エージェント（`retrieve` / `run_sql` / `submit`）と `check_answerable` |
| 精度の訴求 | 統制メトリクスによる決定的回答、SQLファイアウォール | BIRD-Interact と BEAVER のリーダーボード1位（README記載の自己申告） |
| LLM | Amazon Bedrock（既定は Anthropic Claude 系のモデルID）、Cohere Embed v4 | NVIDIA NIM（Nemotron）または**任意のOpenAI互換エンドポイント**。REASONING / NON_REASONING / EMBED / RERANK の4ロール |
| データソース | Glue、JDBC（PostgreSQL / Redshift / MySQL / SQL Server / Oracle / Snowflake）、Databricks、Athenaカスタムコネクタ、Neptune RDF/SPARQL、S3文書 | PostgreSQL、MySQL、Databricks、Snowflake、ClickHouse、Trino、BigQuery、Kyuubi、HeavyDB、DuckDB、SQLite |
| 実行基盤 | **AWSアカウント内のみ**（CDK、Step Functions、ECS/Fargate、Bedrock AgentCore、DynamoDB、DataZone、OpenSearch Serverless など） | Docker Compose / Helm（任意のKubernetes）。**クラウド非依存** |
| 認証・認可 | Cognito / OIDC / SAML、Cedarポリシー、名前空間RBAC、SQLファイアウォール、Lake Formation | Better Auth、SSO、APIトークン、RBAC、Vault（任意）。内部ポート3001/3002は無認証のため、プライベートネットワークに置く必要がある |
| MCPツール | 6種: `list_metrics`、`describe_schema`、`query`、`translate_sparql`、`rag_retrieval`、`graph_traversal` | 読み取り専用の9種: `check_readiness`、`search_terms`、`get_term`、`get_term_columns`、`get_term_sql_attributes`、`get_sql_attribute`、`describe_table`、`check_answerable`、`ask_question` |
| 成熟度・運営 | 0.3.x。**読み取り専用ミラーでPRは受け付けない**（Issueのみ） | v1.3.0。外部からのPR・連携リクエストを歓迎 |
| ライセンス | Apache-2.0（依存の owlready2 は LGPL-3.0） | Apache-2.0 |

---

## 3. 重なる部分（競合になる領域）

同じデータベース群に両方を導入すると、次の機能が重複します。

| 機能 | COA | NAO |
| --- | --- | --- |
| スキーマからの意味付けの自動生成 | Enrichment（Bedrock）で説明・同義語・用語集を生成 → Ontology Induction | Semantic Compilation（説明・Term・同義語・FK推論） |
| 人によるレビュー | Data Steward による `PENDING_REVIEW → APPROVED`、Proposal の承認 | Certify（認定済みマーク） |
| 業務指標の統制 | Metrics（完全なSELECT文、方言別SQL、`ontology_concepts` との紐付け） | SQL attribute / Custom analysis |
| 自然言語→SQL | Tier2 | ReAct エージェント |
| エージェントへの提供 | MCP サーバー（AgentCore上） | MCP サーバー（FastMCP） |
| 共通するソース | PostgreSQL、MySQL、Snowflake、Databricks | 同左 |

**ここに両方を置くと、両者が解消しようとしている「同じ『売上』が複数箇所で別々に定義される」問題を、自分たちで作り出すことになります。** 同じ領域では、どちらを「正（system of record）」にするかを決める必要があります。

---

## 4. 補完になる部分

| 片方にしかない強み | 持っている側 |
| --- | --- |
| 非構造化文書のナレッジグラフ化（GraphRAG）と文書↔テーブルのブリッジ | COA |
| OWL 2の形式オントロジー、推論、SPARQL、既存RDFストアの取り込み | COA |
| FIBO や Schema.org など業界標準オントロジーへのグラウンディング | COA |
| Lake Formation、Cedar、SQLファイアウォールによるAWSネイティブの統制 | COA |
| Redshift、Glue/Athena、Oracle、SQL Server、Athena Federation 経由の任意ソース | COA |
| クラウド非依存（オンプレ、他クラウド、GPU環境）でのデプロイ | NAO |
| 実データで裏付けを取るFK推論、クエリ履歴からの指標抽出、テーブルファミリーの検出 | NAO |
| ベンチマークで上位の text-to-SQL エージェントと、回答可能性の判定（`check_answerable`） | NAO |
| BigQuery、ClickHouse、Trino、DuckDB など | NAO |
| NIM / OpenAI互換モデルを選べること（Bedrock 非依存） | NAO |
| KumoRFM による予測（任意） | NAO |
| Ossie によるベンダー中立なエクスポート（現行仕様準拠） | NAO |

---

## 5. 相互運用の実態（Apache Ossie / OSI）

### 5.1 両者とも「同じ規格」を名乗っている

- COA の `external-docs/content/metrics.md` には、次のように書かれています。
  > the schema originally published as **Open Semantic Interchange (OSI)**, now developed at the Apache Software Foundation as **Apache Ossie (incubating)** … Ontology Accelerator's importer/exporter currently targets OSI v1.0, predating the Ossie rename
- NAO はメトリクス、データセット、リレーションに加えて、オントロジー層とマッピングまでを Ossie YAML でインポート/エクスポートします（`auto_ontology/server/model_interchange/service.py`）。変換には apache/ossie-converters の `nvidia/` コンバータを使い、`pyproject.toml` でコミットを固定しています。
- ossie-converters には NVIDIA 用のコンバータがありますが、**COA 用はありません**。

### 5.2 そのまま渡すと互いに読み込めない（コードで確認）

| 項目 | COA（`packages/metric-service/src/coa_metrics/osi_parser.py`、`validator.py`） | 現行 Ossie / NAO コンバータ（`ossie-converters/nvidia/.../native_converter.py`） |
| --- | --- | --- |
| バージョン表記 | ルートに `osi_spec_version: "1.0"` が必須で、完全一致しないとエラー | ルートに `version: 0.3.0.dev0`。0.3.x 系以外はエラー |
| ルートのキー | `osi_spec_version`、`datasets`、`metrics` | `version`、`name`（必須）、`description`、`ai_context`、`datasets`、`relationships`、`metrics`、`nonportable_extensions`。**それ以外のキーはエラー** |
| ベンダー拡張 | `custom_extensions`（`vendor_name: COA`） | `nonportable_extensions`。Ossie #522（2026-11-10）で改名された破壊的変更で、**旧名は検証を通らない** |
| メトリクス式 | **完全な SELECT 文が必須**。`SUM(orders.total)` のような集計断片は 400 で拒否される（`check_select_shape`） | データセットのフィールドを参照する**集計式**（例: `SUM(orders.subtotal) / COUNT(DISTINCT customers.customer_id)`） |
| データセット | データソースとの紐付けにだけ使う（`data_source_id`） | `source` が `database.schema.table` に解決できないとエラー |
| 交換範囲 | メトリクスのみ | セマンティックモデル全体（+ オントロジー + マッピング） |

この結果、次のようになります。

- **NAO → COA**: `osi_spec_version` が無いためパースで失敗します。この行を足したとしても、メトリクス式が完全な SELECT ではないため、COA の検証で拒否されます。
- **COA → NAO**: ルートの `osi_spec_version` が未対応キーとしてエラーになり、`version` と `name` も欠けているため失敗します。また NAO コンバータは、Ossie→NAO の変換で `ai_context`、同義語、カスタム拡張を落とします（コンバータ README の Limitations に記載）。

> 注: この判定は両者のパーサとバリデータのソースコードを静的に読んで得たものです。サンドボックスでは、ダウンロードしたコードを実行する動作検証が許可されなかったため、実際の変換はまだ試していません。

### 5.3 オントロジー（OWL）同士の連携

- COA は `DownloadOntology` API で**Turtle**を出力でき、Turtle / RDF/XML / JSON-LD を取り込めます。
- NAO は OWL/RDF を直接は扱いません。Ossie のオントロジー層は `iri` フィールドで OWL/RDF の語彙と対応付けられる設計ですが、NAO はそれを OWL として出力しません。
- 理論上は「NAO → Ossie オントロジー → LinkML（ossie-converters の `linkml/`）→ OWL → COA にアップロードしてグラウンディング対象にする」という経路が組めます。ただし、各段階でロスがあり（LinkML コンバータ自身が非対応の機能を明記している）、**公式に検証された経路ではありません**。

---

## 6. 共存パターン

| # | パターン | 実現性 | 注意点 |
| --- | --- | --- | --- |
| A | **データ領域で分ける**: AWS内のデータ（Redshift、Glue/S3、文書）は COA、AWS外（BigQuery、オンプレ、ClickHouse など）は NAO。エージェントに両方の MCP をつなぐ | **すぐ可能**（設定だけ） | エージェントのルーティング（どちらに聞くか）と、跨りクエリができない点。定義が重複しないよう、領域の境界を明確にすること |
| B | **NAO を生成器、COA を統制・公開層にする**: NAO の FK推論や SQL attribute を下書きとして使い、COA の Metrics / Ontology に登録する | **自作のブリッジが必要** | Ossie 0.3 → OSI 1.0 の変換、集計式を完全な SELECT に包む処理、`data_source_id` の付与が必要。オントロジーは LinkML 経由で OWL にする（ロスあり） |
| C | **COA を正にして NAO を回答エンジンにする**: COA の指標とオントロジーを NAO に渡し、NAO の text-to-SQL 精度を活かす | **難しい** | COA の完全な SELECT 文を Ossie の集計式に分解するSQL書き換えが必要。OWL の構造は NAO のモデルに落とすと失われる。ガバナンス（Cedar / Lake Formation）は引き継がれない |
| D | **NAO を AWS 上で動かす**: Helm で EKS に載せ、モデルは自前ホストの NIM など OpenAI 互換エンドポイントを使う | **可能** | COA と同じアカウントに置けるが、それで連携が生まれるわけではない。Redshift/Athena 用の公式コネクタは無い |

---

## 7. 選び方の目安

- **COA を主にする**: AWS中心である、文書も含めた統制されたナレッジ基盤が要る、OWLや業界オントロジー（FIBO など）や推論が要る、Lake Formation / Cedar で厳密に統制したい。
- **NAO を主にする**: マルチクラウドやオンプレ、構造化DBの分析QAの精度を最優先する、少ない手間で早く立ち上げたい、Bedrock 以外のモデルを使いたい、ベンダー中立の Ossie で持ち運びたい。
- **両方使う場合**: パターン A（データ領域で分ける）が最も現実的です。同じテーブル・同じ指標を両方で管理するのは避けるべきです。将来、COA が現行 Ossie（0.3 系以降）に追従すれば、パターン B/C のハードルは大きく下がります。COA の Issue や Ossie のリリース（現状の最新リリースは 0.1.1、開発版は 0.3.0.dev0）を追うことを推奨します。

---

## 8. 調査の範囲と限界

- 各リポジトリの main ブランチ（上表のコミット）を読んだ結果です。COA は「main ではなくリリースタグを使うこと」を推奨しており、タグ版とは差がある可能性があります。
- ベンチマーク順位は NAO の README の記載で、独自には検証していません。
- Ossie の互換性判定は静的なコード読解によるもので、実行による検証はしていません（§5.2 の注）。
- 両社の公式な提携や連携ロードマップに関する記述は、どちらのリポジトリにも見当たりませんでした（相手のプロダクト名への言及もありません）。

---

## 9. クラウド依存性・LLM依存性（AWS と Alibaba Cloud に共通の仕組みで展開する前提）

### 9.1 クラウド依存性: NAO が優位

| | COA | NAO |
| --- | --- | --- |
| AWS で動くか | ○ | ○（EKS などの Kubernetes、または Docker Compose） |
| Alibaba Cloud で動くか | **×**（作り直しに近い） | **○**（ACK などの Kubernetes、または Docker Compose） |
| 根拠 | インフラが AWS CDK で書かれている。Neptune、OpenSearch Serverless、DataZone、Step Functions、Lambda、Bedrock AgentCore、Cognito、DynamoDB、Lake Formation、Athena、Glue を前提にしている。Python パッケージのうち 92 ファイルが boto3 を使う | コンテナ（Next.js / FastAPI）と Postgres + pgvector だけで構成される。Helm チャート（`helm/auto-ontology/`）に pgvector の Postgres も含まれる |

### 9.2 LLM 依存性: NAO が優位（ただし NVIDIA 寄りの前提が残る）

- **COA**: Amazon Bedrock 専用です（既定は Claude 系のモデルID、埋め込みは Cohere Embed v4）。OpenAI 互換 API など他の LLM を呼ぶコードはありません。
- **NAO**: 既定は NVIDIA NIM（Nemotron）ですが、エンドポイント・APIキー・モデル名を4つのロールごとに差し替えられます。コードで確認した注意点は次のとおりです。
  1. **チャット**: モデル名が `openai/`、`azure/`、`aws/` で始まる場合だけ `ChatOpenAI`（構造化出力に対応）で呼ばれ、それ以外は `ChatNVIDIA` で呼ばれます（`auto_ontology/utils/llm_invoke.py`）。Qwen などを使う場合は、モデル名を付け替えられる OpenAI 互換ゲートウェイを挟むのが無難です。
  2. **埋め込み**: OpenAI の `/embeddings` API を使いますが、ベクトルは **2048 次元が前提**で、コードの既定値として固定されています（`auto_ontology/vdb/postgres.py`）。他のモデルを使う場合は次元を合わせる必要があります。
  3. **リランク**: NVIDIA の ranking 形式か、`/rerank` 形式（`query` / `documents` を送り `relevance_score` を受け取る）の API を使います。オントロジー生成時のブリッジテーブル処理でだけ使われます。

### 9.3 共通展開の推奨構成

- 本体には NAO を使い、Helm で EKS（AWS）と ACK（Alibaba Cloud）に同じ構成で展開する。
- LLM はどちらかの方式に統一する。
  - **A. セルフホストで統一**: 両クラウドの GPU ノードで、同じオープンモデル（Nemotron、Qwen など）を NIM / vLLM で動かす。構成も回答品質も揃い、データも外に出ない。
  - **B. ゲートウェイで各クラウドのLLMを使い分け**: AWS は Bedrock、Alibaba は Model Studio を使う。GPU は不要だが、モデルが違うので回答品質が揃わない。
- 未確認の点
  - Alibaba 側のデータベースのうち PolarDB / RDS / AnalyticDB（PostgreSQL / MySQL 互換）は、NAO の PostgreSQL / MySQL コネクタでつながる可能性が高いが、検証していない。MaxCompute のコネクタは無い。
  - AWS 側の Redshift / Athena 用の公式コネクタは無い。
  - 中国リージョンを使う場合は、NVIDIA のホスト型 API（build.nvidia.com）への接続とデータ越境の規制を確認する必要がある。
- COA は、AWS 側だけで文書検索や OWL が必要になったときの追加候補にとどまる（共通基盤にはならない）。

---

## 10. NVIDIA 側での文書（PDF / Word など）の扱い

### 10.1 Auto Ontology 単体では扱えない

- Auto Ontology の取り込み対象はデータベースだけです。PDF や Word を取り込む機能はありません。
- 唯一それに近いのが `auto_ontology/conversations/` で、**チャットの会話記録**からナレッジグラフを作る機能です（BEAM ベンチマーク用）。回答エージェントから使えるようにする部分は、`docs/conversation-retrieval-plan.md` では「A plan, not a built thing（計画段階）」と書かれています。しかし**コード上は 2026-11-24〜25 のコミットで実装済み**です（`react/loop.py` の `retrieve(purpose="conversation")`、既定はオフ）。設計書の記述が古いままになっています（§14 で訂正）。

### 10.2 NVIDIA が用意している組み合わせ: Deep Researcher Agent Blueprint

[NVIDIA-AI-Blueprints/aiq](https://github.com/NVIDIA-AI-Blueprints/aiq)（現名 Deep Researcher Agent Blueprint、調査コミット `951a1a1`、2026-10-10）に、**表データは Auto Ontology、文書は知識層**に任せて、エージェントが両方を使い分ける構成があります。

```
質問 → Deep Researcher（Data Science Agent）
        ├─ 表データ   → Auto Ontology（旧名 GSF）: catalog_search / text_to_sql / text_to_pql
        ├─ 文書       → 知識層（knowledge_search）: 文書のアップロードと検索
        └─ Web 検索   → Tavily など（任意）
```

- 設定例は `configs/config_web_data_science_hybrid.yml` です。`gsf`（表データ）と `knowledge_layer`（文書）を同時に有効にしています。
- 説明は `docs/source/architecture/agents/data-science-agent.md` にあります。
- **GSF = Auto Ontology である根拠**
  - apache/ossie-converters の `nvidia/README.md` に「NVIDIA Auto Ontology (formerly GSF)」とある。
  - `sources/gsf/src/gsf/client.py` が呼ぶ API（`POST /api/question-entity-coverage`、`POST /api/chat/completions` の `target_db` / `prediction`）が、Auto Ontology の OpenAPI と一致する。
- デプロイ: Helm チャート（`deploy/helm-charts-k8s`）がある。
- LLM: 既定は NIM。NeMo Agent Toolkit の `_type: openai` で OpenAI 互換の LLM にも切り替えられる。

### 10.3 文書の取り込み方式（知識層のバックエンド）

| バックエンド | 文書の読み取り | GPU | 備考 |
| --- | --- | --- | --- |
| `nemo_retriever`（[NVIDIA/NeMo-Retriever](https://github.com/NVIDIA/NeMo-Retriever)、旧 nv-ingest） | **高品質**: 本文、表、グラフ、インフォグラフィック、OCR。PDF / DOCX / PPTX など | 必要（ローカルGPU）。または NVIDIA のホスト型 / 自前ホストの NIM を呼ぶ | 現在も開発が続いている。Helm チャートあり。格納先は LanceDB |
| `opensearch` | **文字だけ**（pypdf / docx2txt / python-pptx）。表や画像は扱わない | 不要 | OpenSearch を自前で立てれば両クラウドで共通にできる |
| `llamaindex` | 文字。設定すれば PDF の表（pdfplumber）と画像（VLM でキャプション付け）も読む | 不要（画像には VLM が必要） | 開発・試作向け（ChromaDB） |
| `foundational_rag` | 高品質 | 必要 | 中身は NVIDIA RAG Blueprint。**2026年10月に非推奨**（新規の本番利用は推奨されない） |
| `azure_ai_search` | — | — | Azure 専用なので今回は対象外 |

### 10.4 COA の文書処理との違い

| | COA | NVIDIA の組み合わせ |
| --- | --- | --- |
| 文書の扱い | 文書から実体と関係を抜き出して**ナレッジグラフ**にする。文書からのオントロジー誘導も、文書の概念とテーブルの対応付け（Bridging documents to tables）もある | 文書は**ベクトル検索（RAG）**として持つ。オントロジーには組み込まない |
| 表データとの関係 | 1つのオントロジーの中で文書とテーブルがつながる | 文書と表は別々に持ち、エージェントが質問ごとに両方を調べて答えをまとめる |
| 得意な質問 | 「契約書に書かれた条件」と「DBの売上」を、概念のレベルで結びつける質問 | 「DBで数字を出し、文書で根拠や背景を添える」質問 |
| クラウド | AWS のみ | Kubernetes があれば AWS / Alibaba Cloud 共通 |

### 10.5 注意点

- 部品が増えます（Deep Researcher + Auto Ontology + 知識層 + ベクトルDB + LLM）。その分、運用の負担も増えます。
- 表や図を含む PDF やスキャン文書をきちんと読むには、NeMo Retriever（GPU か NVIDIA の API）が必要です。GPU を使わない OpenSearch 方式は文字しか読めません。
- この組み合わせは、設定ファイルとドキュメントを読んで確認したもので、実際に動かしてはいません。

---

## 11. グラフと RAG はどこに実装されているか（AWS の自社サービスとの対比）

### 11.1 NAO もデータを扱っている（扱わないのは「文書」）

- NAO のオントロジーは、実データを使って作られます。各テーブルから最大 1,000 行をサンプリングし、推定した結合関係は**実際に JOIN して行が返ったときだけ**保存します（`docs/architecture.md`）。
- 回答のときは、そのオントロジーを地図にして SQL を組み立て、元のデータベースで実行します（README の例では、「売上」を `invoicelines.extendedprice` と解釈し、5 テーブルを JOIN している）。
- COA も同じで、業務データそのものはグラフに入れません。VKG（Ontop）は「仮想」の名前どおり、元の DB に SQL を投げます。**どちらのオントロジーも「データの地図」であり、データの置き場ではありません。**

### 11.2 部品ごとの対比

| 役割 | COA（AWS の自社サービス） | NVIDIA |
| --- | --- | --- |
| オントロジーの保存 | Neptune（RDF グラフDB） | **Postgres の表をグラフとして使う**。ノードは Database / Schema / Table / Column / Sql / CustomAnalysis、エッジは CONTAINS / FOREIGN_KEY / JOIN / SEMANTIC_FK など（`auto_ontology/catalog/constants.py`）。専用のグラフDBは無い |
| グラフの探索 | SPARQL / openCypher | Postgres から取り出したエッジを Python でたどる（JOIN 経路の最短探索 `find_join_path`、`auto_ontology/dal/attributes.py`） |
| ベクトル検索（RAG） | OpenSearch Serverless | pgvector（Postgres の拡張）。検索対象は**テーブル・列・用語・SQL定義といったメタデータ**で、文書ではない |
| 文書の読み取り | Textract + Unstructured | NAO には無い。別製品の NeMo Retriever |
| 文書 → ナレッジグラフ | Bedrock で抽出 → Neptune（製品の機能） | **製品としては無い**。DGX Spark 向けのデモ `txt2kg`（ArangoDB / Neo4j、GraphRAG は「今後予定」）と、コミュニティのサンプル（GenerativeAIExamples の `community/knowledge_graph_rag`）があるだけ |
| 文書とテーブルの対応付け | あり（Bridging documents to tables） | **無い**（自作が必要） |
| LLM | Bedrock | NIM / OpenAI 互換 |

### 11.3 なぜこうなるか

- NVIDIA はクラウド事業者ではないので、DB やストレージのマネージドサービスを持っていません。提供するのは GPU と、モデル・推論ソフト（NIM、NeMo）です。DB 系の部品は OSS（Postgres、LanceDB、Milvus、OpenSearch、ArangoDB / Neo4j）に任せています。
- **「自社のグラフDB・RAGサービスを持たない」ことと、「どのクラウドでも動く」ことは、同じことの表と裏です。** AWS は自社サービスを束ねているので最初から機能が揃っていますが、そのぶん AWS の外には出られません。

### 11.4 AWS + Alibaba Cloud 共通展開への影響

- 目的が**DB の分析QA**なら、NAO のオントロジーで足りており、意味もある。
- 目的に**文書をナレッジグラフにして DB のオントロジーとつなぐ**ことまで含むなら、NVIDIA 側にその製品はない。自作が必要になる。
  - 文書の読み取り: NeMo Retriever
  - グラフ化: LLM で抽出し、Neo4j などに格納（両クラウドの Kubernetes で自前ホスト）
  - **文書の概念と NAO の用語の対応付け**: 誰も提供していないので、ここは独自開発になる

---

## 12. 前提の訂正: AWS か Alibaba Cloud の「どちらか一方」で完結させる

- **Alibaba Cloud で完結させる場合**、COA はそもそも動かないため、選択肢は NVIDIA 側だけになる。
- **AWS で完結させる場合**に、両者を比べる意味がある。以下の比較はこの前提で行う。

### 12.1 NVIDIA がサポートする RAG とグラフDB

NVIDIA は DB 製品を作っていない。各製品が対応している DB は次のとおり。

| NVIDIA 製品 | 用途 | 対応 DB | 状態 |
| --- | --- | --- | --- |
| Auto Ontology | オントロジー、メタデータ検索 | PostgreSQL + pgvector | 現役 |
| NeMo Retriever Library | 文書の読み取りと RAG | LanceDB（ライブラリのコードで確認できたのは LanceDB だけ） | 現役（安定版 26.08） |
| Deep Researcher（知識層） | 文書検索 | OpenSearch（Amazon OpenSearch Serverless の SigV4 にも対応）、ChromaDB | 現役 |
| RAG Blueprint | 文書 RAG | Elasticsearch（既定）、Milvus（GPU インデックス GPU_CAGRA） | **2026年10月に非推奨** |
| txt2kg（DGX Spark playbook） | 文書 → ナレッジグラフ | ArangoDB、Neo4j | デモ（GraphRAG は「今後予定」） |

- **RAG**: 現役のサポートがある（NeMo Retriever + DB）。
- **グラフDB**: 製品レベルのサポートはない。Neptune に当たるものは NVIDIA 側に無い。

### 12.2 NVIDIA が COA に勝る点（機能のみ。AWS で完結させる前提）

| # | NVIDIA の機能 | COA ではどうか（根拠） |
| --- | --- | --- |
| 1 | 推定した結合関係を、**実際に JOIN して行が返った場合だけ**採用する | LLM がスキーマの要約や説明文から推定し、人が承認する（`relationship_inferrer.py`、`cross_source_relationship_inferrer.py`）。データで検証する処理は見当たらない |
| 2 | **クエリ履歴**（Snowflake の `QUERY_HISTORY` など）から、指標の計算式の候補を自動で抽出する | ドキュメントにクエリ履歴を使う記述はない。指標は人が作成するか、OSI ファイルで取り込む |
| 3 | 運用中のオントロジーを画面や API で直すと**即座に反映**され、次回の自動生成でも直した内容が保たれる | 「An accepted ontology cannot be edited in place」。作り直し（再誘導 → 再承認）が必要 |
| 4 | **回答できるかを事前に判定**する（`check_answerable` が網羅率を返す。足りなければエージェントがユーザーに聞き返す） | MCP に同等のツールはない（テーブルに紐付かないクラスを Tier2 の対象から外す仕組みはある） |
| 5 | **商品名や人名を含む質問**でも、値を実データと照合して絞り込める | PII ガードレールが商品名なども `{NAME}` に伏せてしまい、NL→SQL が失敗する場合があると明記されている（serve.md） |
| 6 | **散らかった DB** への対応: `OLD_ROOMS` / `NEW_ROOMS` のような複製テーブルをファミリーとして区別し、似たテーブルを行数付きで提示する | 該当する機能の記載はない |
| 7 | text-to-SQL のベンチマーク（BIRD-Interact、BEAVER）で1位（自己申告） | 公開されたベンチマークはない |
| 8 | 予測の質問に答えられる（KumoRFM）。ただし**外部サービスにテーブルを送る**ため、1つのクラウドで完結させる要件とは両立しない | 予測機能はない |

同等だったため勝る点から外したもの:

- SQL 実行エラーを受けて自分で直す仕組み（COA にも `sql_agent.py` がある）
- 列の値のサンプリング（COA にもある）
- 文書と DB を横断するエージェント型の回答（COA の Deep Reasoning モード）

---

## 13. COA の文書・グラフ処理を NAO に組み込む（AWS で完結させる前提）

### 13.1 COA の文書・グラフ処理の中身は、独立した OSS ライブラリ

- COA の文書ナレッジグラフ（KG Build）は、AWS が別に公開している **[awslabs/graphrag-toolkit](https://github.com/awslabs/graphrag-toolkit) の `graphrag-lexical-graph`**（Apache-2.0、PyPI で公開）をそのまま使っている。
  - 該当箇所: `packages/sources/documents/kg-build/requirements.txt` で `graphrag-lexical-graph==3.20.0` に固定。Tier3 の検索も同じライブラリ（`packages/context-manager/pyproject.toml`）。
- このライブラリ単体でできること（調査コミット `8bb44f4`、2026-11-30）
  - 文書の読み込み: PDF、DOCX、PPTX、Markdown、CSV、Web など（`indexing/load/readers/providers/`）
  - グラフストア: **Neptune Database / Neptune Analytics、Neo4j**（contrib に FalkorDB）
  - ベクトルストア: **OpenSearch Serverless、pgvector、S3 Vectors**、Neptune Analytics
  - LLM と埋め込み: Bedrock が組み込み済み（他のモデルも拡張で追加できる）
  - **MCP サーバーを内蔵**（`protocols/mcp_server.py` の `create_mcp_server`）
  - マルチテナント、継続取り込み、バージョン管理された更新
- COA 固有で、ライブラリに含まれない部分
  - 文書の前処理: スキャンPDFを Textract で OCR し、Unstructured でテキスト化する
  - 文書とテーブルの橋渡し（`bridge_to_tables`）
  - OWL 化と推論
  - Cedar による認可

**つまり、COA を移植しなくても、同じライブラリを NAO の横に置けば、COA と同じ方式の文書グラフが手に入る。**

### 13.2 組み込みの3段階

| 段階 | やること | 効果 | 手間 |
| --- | --- | --- | --- |
| 1. つなぐ | エージェントに MCP を2本つなぐ: NAO（DB の数字）と GraphRAG Toolkit の MCP（文書・グラフ） | COA の Deep Reasoning 相当。例: 「先月の売上は収益認識ポリシーと整合しているか」に、数字と文書の両方で答える | 小（設定のみ。どちらのコードも改造しない） |
| 2. 橋渡し | 各 NAO 用語・列について文書から該当箇所を検索 → LLM が定義文を書く → `PATCH /api/terms/{id}` や `PATCH /api/terms/{id}/column-attributes/{attr_id}` で説明に書き戻す → NAO の画面で人が確認・認定する | **文書にしか書かれていない意味**（コード値の意味、似た列の使い分けなど）が NAO の SQL 生成に効く。NAO の「直すと即反映され、再生成でも保持される」性質と相性が良い | 中（バッチ処理を1本自作。COA の bridge の仕様が参考になる: `ontologies.md` の「Bridging documents to tables」） |
| 3. 内蔵 | NAO の回答エージェント自体に文書検索ツールを足す。会話記録で実装済みの「SQL 以外の情報源を `retrieve` の `purpose` に足す」方式（`calculation` / `information` / `conversation` の3つの情報源の切り替え）に、文書を4つ目として足す | 1回の質問の中で、SQL と文書を行き来して答える | 大（フォークするか、本家に PR を送る。NAO は PR を受け付けている） |

推奨は **段階1 + 段階2**。段階3は、本家が会話記録向けの拡張を実装するかどうかを見てから判断する。

### 13.3 AWS 上の構成イメージ

```
[S3: 文書] → GraphRAG Toolkit（ECS / Lambda のバッチ。スキャンPDFは Textract を前段に追加）
                → Neptune（グラフ）+ OpenSearch Serverless（または Aurora の pgvector）
[業務DB]   → NAO（EKS / ECS + Aurora PostgreSQL、pgvector）
橋渡しバッチ: GraphRAG で文書を検索 → Bedrock で定義文を作成 → NAO の API で説明を更新 → 人が認定
エージェント: MCP で NAO と GraphRAG Toolkit の両方を呼ぶ
```

- 文書側の LLM は Bedrock。NAO 側の LLM は、EKS の GPU で動かす NIM か、OpenAI 互換ゲートウェイ経由の Bedrock（§9.2 の注意点を参照）。

### 13.4 組み込んでも手に入らないもの

- **OWL の形式オントロジー、推論、SPARQL、FIBO などとの対応付け**。NAO のモデルは OWL ではないので載せられない。
- **権限の一元管理**。COA は Cedar で文書も DB もまとめて制御する。組み合わせ構成では、NAO の権限と文書側の権限を別々に作る必要がある。GraphRAG Toolkit にはテナント分離はあるが、ユーザー認証・認可は自作になる。
- **統一された画面**。
- ここまでの判断は、コードとドキュメントを読んで行ったもので、実際には動かしていない。

---

## 14. COA の Tier1 / 2 / 3 と NAO の対応

### 14.1 対応表

| COA | 中身 | NAO で相当するもの |
| --- | --- | --- |
| **Tier1** | 登録済みの指標に名前・同義語で一致したら、保存済みの SQL を**LLM を使わずそのまま実行**する（決定的） | **無い**。登録済みの SQL 定義（SQL attribute、custom analysis）はあるが、`retrieve` が「参考」としてエージェントに見せるだけで、最終的な SQL は毎回 LLM が書く。定義を直接実行する API も無い（API は作成・更新・検証のみ） |
| **Tier2** | NL→SQL（と NL→SPARQL / Ontop） | **ReAct エージェントの `calculation` 情報源**。これが NAO の本体。SPARQL は無い |
| **Tier3** | 文書のベクトル検索とグラフ探索を並行して行い、LLM が答えを合成する | **文書を対象とするものは無い**。近いものが2つある。`information` は、カタログやオントロジーについて SQL なしの文章で答える（既定オン）。`conversation` は、過去の会話記録を検索して答える（既定オフ。2026-11-24〜25 に実装） |
| 振り分け | カスケード: Tier1 → 2 → 3 の順に安い方から試し、確信できたらそこで終了。Tier2 の確信度が 0.3 未満なら Tier3 へ | **振り分け層は無い**。1つの LLM エージェントが毎回ツールを選ぶ（COA の Deep Reasoning モードに近い）。事前の判定には `check_answerable` を使う |
| （COA には無い） | — | `predict`: KumoRFM による予測（外部サービス） |

根拠:

- `auto_ontology/retrieval/text_to_sql/pipeline.py`（常に ReAct エージェントを通る）
- `react/mode.py`（ツールは retrieve / run_sql / submit / predict / grep）
- `text_to_sql/state.py`（`SOURCE_DEFAULTS = {"calculation": True, "information": True, "conversation": False}`）
- `docs/openapi/auto-ontology-api.json`（SQL attribute と custom analysis には実行用のエンドポイントが無い）

### 14.2 違いが意味すること

- **Tier1 が無いことの影響**: 「今月の売上」のような定番の KPI でも、毎回 LLM が SQL を書く。そのため、同じ質問に対して常に同じ SQL になるという保証が無く、応答時間と LLM のコストも毎回かかる。登録済みの定義はエージェントに渡されるので、COA で言えば「Tier1 で一部だけ一致し、定義を添えて Tier2 に回す」経路が常に走っている状態に近い。
- **Tier3 が無いことの影響**: 文書を根拠にした回答はできない（§10、§13 の組み合わせで補う）。

### 14.2.1 オントロジーはどの Tier で使われるか

- **COA**: オントロジーを主に使うのは Tier1（指標がオントロジーの概念に紐付く）と Tier2（NL→SQL / NL→SPARQL）。**既定の Tier3（`lexical-baseline`）は、正式なオントロジーを使わない**。serve.md に「No formal ontology」とあり、文書から抽出した lexical graph を読む。正式なオントロジーを読むのは、`hand-rolled` と `deep-reasoning` を選んだ場合だけ。
- **NAO**: Tier2 相当のエージェントが、毎回オントロジーを検索する（`retrieve`）。そこで使う表・列、JOIN 経路（`find_join_path`）、計算式を決めて SQL を書く。
- つまり、**どちらもオントロジーの主な使い道は Tier2（質問を正しい SQL に変換すること）**。Tier3 は文書のための層。
- NAO に RAG やグラフDBをつなぐ場合、別の層はできない。Tier2 相当のエージェントの道具として足すか（NAO を改造する）、外側の上位エージェントから NAO と RAG を並べて呼ぶ（改造は不要）ことになる。どちらも COA で言えば Deep Reasoning の形になる。

### 14.2.2 オントロジーとグラフRAGの関係

| | オントロジー | グラフRAG |
| --- | --- | --- |
| 中身 | **言葉の定義と、そのつながり**（「売上」とは何か、どの表のどの列か、顧客と注文はどうつながるか） | **文書から抜き出した個々の事実**（「A社は2024年にB社と契約」「契約書Xの支払期限は30日」） |
| 作り方 | AI が下書きし、人が確認・認定する | LLM が文書から自動で抽出する（通常、人は確認しない） |
| 主な用途 | 質問を正しい SQL に変換する（Tier2） | 文書の検索と、文書をまたいだ事実のつなぎ合わせ（Tier3） |

- 両者は**別の層**であり、なくても互いに成り立つ。COA の既定の Tier3 も、正式なオントロジーなしでグラフRAG を動かしている（§14.2.1）。
- つなぐと、例えば文書の「A社」をオントロジーの「顧客」と対応付けられ、DB と文書を結びつけた回答ができる。COA の bridge がこれにあたる。
- **グラフRAG は必須ではない**

| やりたいこと | 必要なもの |
| --- | --- |
| DB の数字を正しく出す | オントロジーだけ（NAO） |
| 文書から該当箇所を探して答える | 通常の RAG（ベクトル検索）で足りることが多い |
| 文書の知識で DB の意味を補う（コード値の意味など） | 通常の RAG と橋渡し処理（定義文の材料は、文書の該当箇所を検索して集める） |
| 複数の文書をまたいで事実をつなぐ（例:「A社の案件の担当者が、他に担当している案件は？」） | **グラフRAG** |

### 14.2.3 ユースケース別: グラフRAG を持つべきか

検討したユースケースは次の2つ。

- ① 属性表から、個人ごとの行動を提案する
- ② 複数の設計帳票や基準書から、次の工程を先読みして提案する

| | ① 属性表 → 個人の行動提案 | ② 設計帳票・基準書 → 次工程の先読み |
| --- | --- | --- |
| グラフRAG | **不要** | **グラフは必要**。ただし自動抽出のグラフRAGではなく、**オントロジーの型に沿って作り、人が確認したナレッジグラフ**が本体。自動のグラフRAG やふつうの RAG は根拠の検索用の補助 |
| 理由 | 属性も、人・組織・資格などのつながりも、すでに表とキーに入っている。提案の質を決めるのは「属性 → 分類 → 適した行動」というルールで、文書から作るグラフではない | 先読みには「前工程 → 後工程」「帳票の値が条件を満たす → 条項が適用される → 必要な検査」といった多段のつながりをたどる必要がある。自動抽出だと関係の名前や粒度がばらつく（「前工程」「先行作業」「〜の後に実施」が別の関係になる）ため、たどれない |
| 必要なもの | オントロジー（属性の意味、分類の定義、行動の対応）＋ルール。根拠を示すならふつうの RAG。行動の予測が要るなら予測モデル | 工程オントロジー（工程・帳票・条項・条件・成果物と、その関係の種類）、型付きのナレッジグラフ、帳票の記入状況（できれば表に取り込む）、基準書本文の RAG |

AWS の部品との対応:

- GraphRAG Toolkit の `preferred_entity_classifications` に、オントロジーのクラス名を渡せる。これで抽出する実体の分類を型に寄せられる（関係の型までそろえられるかは要確認）。
- 同じリポジトリの **BYOKG-RAG**（Bring Your Own KG）は、自前で用意したナレッジグラフに対して、多段の経路探索や Cypher で質問に答える仕組みで、Neptune に対応している。② の「型付きグラフに対する質問応答」に合う。

**選定への影響**: どちらのユースケースでも、NAO の強み（DB の数字を正確に出す SQL）は中心にならない。NAO のオントロジーは「DB の表・列の意味」を表すもので、工程・条項・ルールといった概念は持てない。① と ② の土台としては、OWL と Neptune を持つ AWS 側（COA、GraphRAG Toolkit、BYOKG-RAG）の方が合う。ただし、どちらの製品にも「工程の先読み」機能そのものは無い。工程オントロジーの設計、型付きグラフの構築、先読みのロジックは自作になる。

### 14.2.4 ① と ② で AWS の方が適しているか

- **② は明確に AWS が適している**
  - COA の RDF グラフソース（`RDF_SPARQL`、既定オフ、`SCL_GRAPH_SOURCES=on` で有効化）は「bring your own ontology」の仕組み。自作の工程オントロジーをアップロードし、型付きのナレッジグラフ（実際の工程・条項などを RDF で表したもの）を Neptune に置けば、NL→SPARQL で直接質問できる（sources.md）。
  - これに、文書の取り込み、GraphRAG Toolkit、BYOKG-RAG、文書とテーブルの橋渡しも揃っている。
  - NAO には、これらに相当するものが無い。
  - 制約: COA の Deep Reasoning はグラフソースを扱えない（serve.md）。先読みのロジックは自作になる。
- **① はどちらとも言えないが、やや AWS 寄り**
  - AWS が有利な点
    - **個人データの統制**: Cedar、SQL ファイアウォールでの列の拒否、Lake Formation。
    - **分類ルール**を OWL の定義として持てる。
    - 規程などの文書を根拠として扱える。
  - NAO が有利な点
    - 属性表が多く、散らかっている場合でも、正確な SQL を書ける。
    - 分類の条件を、認定済みの SQL 定義（SQL attribute）として持てる。
    - 行動予測（KumoRFM）がある。ただし外部サービスなので、AWS で完結させる要件とは両立しない。
- **結論**: 1つの基盤で ① と ② の両方を扱うなら AWS。ただし AWS の利点は「必要な部品が揃っている」ことであって、提案ロジックや先読みロジックは、どちらを選んでも自作になる。

### 14.2.5 再評価: ① と ② を別のユースケースとして評価する

**前提の訂正**: ① と ② は別々のユースケースであり、同じ基盤で扱う必要はない。

- ① ユーザープロファイル分析
- ② 業務効率化

§14.2.4 の「1つの基盤で扱うなら AWS」は、この前提では成り立たないため、個別に評価し直す。

#### ① ユーザープロファイル分析 → NAO が有利（個人データの権限制御は補う必要がある）

| 観点 | NAO | COA |
| --- | --- | --- |
| 属性表に対するさまざまな分析質問 | ReAct による text-to-SQL（ベンチマーク1位は自己申告）。実データで検証した JOIN、散らかったテーブルへの対応、`check_answerable` | Tier1 は登録済みの指標向け。Tier2 の精度は公開されていない。FK 推論はデータで検証しない |
| セグメントの定義 | 認定済みの SQL attribute として持てる。運用中に直すとすぐに反映される | 指標（完全な SELECT 文）、または OWL の定義。承認済みのオントロジーは直接編集できない |
| 個人名・メールアドレスを含む質問 | 実データの値と照合して絞り込める | **PII ガードレールが質問と回答の両方で名前・メールアドレスなどを伏せる**。伏せられた値で絞り込む SQL は実行されないため、その質問は表から答えられない。本番環境では無効にできず、リクエストごとの切り替えも無い（deploying.md「PII masking in questions」） |
| 行動の予測（提案の材料） | `predict`（KumoRFM）。ただし**ホスト型の外部サービスにテーブルを送る**ため、採用には要確認 | なし |
| 個人データの権限制御 | PII 列を検出してタグを付け、その列の値をサンプルや埋め込みから除外する。接続単位でスキーマやテーブルを許可・拒否できる。API はロールで認可する。**利用者ごとの表・列の制限は確認できなかった**。Vault を使わない場合、接続の認証情報は Postgres に暗号化されずに保存される | **利用者ごとの許可表・禁止列**（SQL ファイアウォール）、Cedar、Lake Formation |

- 判断の分かれ目: **利用者ごとに見せる範囲を細かく変える必要があるか**。
  - 社内の分析担当が使うなら NAO が有利。権限制御は、DB 側で読み取り専用ユーザーやビューを分けて補う。
  - 現場の担当者がそれぞれ自分の顧客だけを見る、といった細かな制御が必須なら、COA の統制が決め手になる。

#### ② 業務効率化（設計帳票・基準書 → 次工程の先読み） → COA が有利（§14.2.3、§14.2.4 から変更なし）

#### 両方を採用する場合

- ① は NAO、② は COA と、**ユースケースごとに分ければ共存できる**。扱うデータも定義も重ならないので、§3 で指摘した「同じ指標の二重管理」は起きない。
- 代償は、2つの基盤を運用すること（認証、監視、アップデートの追従）。

### 14.3 NAO で Tier 構成を再現する場合（AWS で完結）

| Tier | 実現方法 |
| --- | --- |
| Tier1 相当 | **自作**。質問を NAO の SQL attribute の名前・同義語と照合し、一致したら保存済みの SQL を自前の実行系でそのまま実行する。SQL は `GET /api/sql-attributes/{id}` で取得できる |
| Tier2 相当 | NAO の ReAct エージェント（`ask_question`） |
| Tier3 相当 | GraphRAG Toolkit（§13）の MCP |
| 振り分け | エージェントに任せる（Deep Reasoning 型）か、`check_answerable` の網羅率を使ってカスケードを自作する |
