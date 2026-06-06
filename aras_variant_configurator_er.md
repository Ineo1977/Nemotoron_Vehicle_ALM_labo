# ARAS Innovator Variant Configurator ER Diagram

This document contains the ER diagram for the ARAS Innovator Variant Configurator (Variant Management) database schema using Mermaid.

## ER Diagram (Mermaid)

```mermaid
erDiagram
    %% ==========================================
    %% 1. Variability Logic (変動ロジック定義)
    %% ==========================================
    vm_VariabilityItem {
        string id PK "主キー"
        string item_number "管理番号"
        string name "バリアビリティ名"
        string description "説明"
    }

    vm_VariabilityItemFeature {
        string id PK "主キー"
        string source_id FK "外部キー -> vm_VariabilityItem"
        string related_id FK "外部キー -> vm_Feature"
    }

    vm_Feature {
        string id PK "主キー"
        string name "特徴名 (例: Color)"
        string label "ラベル"
        string selection_type "選択タイプ (Single/Multiple)"
    }

    vm_FeatureOption {
        string id PK "主キー"
        string source_id FK "外部キー -> vm_Feature"
        string related_id FK "外部キー -> vm_Option"
    }

    vm_Option {
        string id PK "主キー"
        string name "オプション名 (例: Red)"
        string label "ラベル"
    }

    %% ==========================================
    %% 2. Configuration Rules (ルール定義)
    %% ==========================================
    vm_VariabilityItemRule {
        string id PK "主キー"
        string source_id FK "外部キー -> vm_VariabilityItem"
        string related_id FK "外部キー -> vm_Rule"
    }

    vm_Rule {
        string id PK "主キー"
        string name "ルール名"
        string rule_type "ルールタイプ (Exclusion/Inclusion/etc.)"
        string rule_expression "ルール論理式 (XML/JSON)"
    }

    %% ==========================================
    %% 3. Product Structure (150% BOM 構造)
    %% ==========================================
    vm_BreakdownItem {
        string id PK "主キー"
        string item_number "管理番号"
        string name "構成品目名"
    }

    vm_BreakdownItemComponent {
        string id PK "主キー"
        string source_id FK "外部キー -> vm_BreakdownItem"
        string related_id FK "外部キー -> vm_VariableComponent"
    }

    vm_VariableComponent {
        string id PK "主キー"
        string name "変数コンポーネント名"
        string description "説明"
    }

    vm_VariableComponentAsset {
        string id PK "主キー"
        string source_id FK "外部キー -> vm_VariableComponent"
        string related_id FK "外部キー -> Part"
    }

    Part {
        string id PK "主キー"
        string item_number "部品番号"
        string name "部品名"
        string state "ステータス (Released 等)"
    }

    vm_UsageCondition {
        string id PK "主キー"
        string name "適用条件名"
        string expression_xml "評価論理式 (XML)"
        string source_id FK "外部キー -> リレーションシップ (Asset/Part BOM 等)"
    }

    %% ==========================================
    %% 4. Selection Sets (ユーザーの選択設定)
    %% ==========================================
    vm_SelectionSet {
        string id PK "主キー"
        string name "選択セット名"
        string variability_item_id FK "外部キー -> vm_VariabilityItem"
    }

    vm_SelectionSetSelection {
        string id PK "主キー"
        string source_id FK "外部キー -> vm_SelectionSet"
        string related_id FK "外部キー -> vm_Selection"
    }

    vm_Selection {
        string id PK "主キー"
        string feature_id FK "外部キー -> vm_Feature"
        string option_id FK "外部キー -> vm_Option"
    }

    %% ==========================================
    %% リレーションシップの定義 (Aras標準スキーマ準拠)
    %% ==========================================
    vm_VariabilityItem ||--o{ vm_VariabilityItemFeature : "特徴を定義 (Contains)"
    vm_Feature ||--o{ vm_VariabilityItemFeature : "参照される"

    vm_Feature ||--o{ vm_FeatureOption : "選択肢を持つ"
    vm_Option ||--o{ vm_FeatureOption : "割り当てられる"

    vm_VariabilityItem ||--o{ vm_VariabilityItemRule : "ルールを保有"
    vm_Rule ||--o{ vm_VariabilityItemRule : "適用される"

    vm_VariabilityItem ||--o{ vm_SelectionSet : "構成スコープを定義"
    vm_SelectionSet ||--o{ vm_SelectionSetSelection : "選択リストを持つ"
    vm_Selection ||--o{ vm_SelectionSetSelection : "includes"

    vm_Feature ||--o{ vm_Selection : "対象特徴"
    vm_Option ||--o{ vm_Selection : "選択値"

    vm_BreakdownItem ||--o{ vm_BreakdownItemComponent : "下位アイテム定義"
    vm_VariableComponent ||--o{ vm_BreakdownItemComponent : "構成要素"

    vm_VariableComponent ||--o{ vm_VariableComponentAsset : "実部品候補を紐付け"
    Part ||--o{ vm_VariableComponentAsset : "実部品"

    vm_VariableComponentAsset ||--o| vm_UsageCondition : "適用条件を持つ (Governed by)"
```

## Data Model Explanation

1. **Variability Logic**: Define the features, options, and rules that restrict how features can be combined.
2. **Breakdown Structure**: The product structure containing modular variables (`vm_VariableComponent`) linked to physical `Part` assets.
3. **Usage Conditions**: Logic evaluated by the Configurator Services API that determines if parts are included in a resolved BOM based on selected options.
4. **Selection Sets**: Reusable configuration profiles chosen by users, which are resolved using the usage conditions to output a 100% BOM.
