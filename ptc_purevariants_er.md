# PTC pure::variants Data Model ER Diagram

This document describes the Product Line Engineering (PLE) and variant configuration data model of PTC pure::variants (formerly pure-systems) in Mermaid format.

## ER Diagram (Mermaid)

```mermaid
erDiagram
    %% ==========================================
    %% 1. Project and Scope
    %% ==========================================
    Project {
        string id PK "主キー"
        string name "プロジェクト名"
    }

    ConfigurationSpace {
        string id PK "主キー"
        string name "構成スペース名"
        string project_id FK "外部キー -> Project"
    }

    %% ==========================================
    %% 2. Feature Model (Problem Domain / 問題領域)
    %% ==========================================
    FeatureModel {
        string id PK "主キー"
        string name "フィーチャーモデル名"
        string project_id FK "外部キー -> Project"
    }

    Feature {
        string id PK "主キー"
        string name "フィーチャー一意識別子 (例: LED_HEADLIGHTS)"
        string label "ラベル (表示名)"
        string type "バリエーションタイプ (Mandatory/Optional/Alternative/Or)"
        string parent_feature_id FK "自己参照キー (親子ツリー構造用)"
        string feature_model_id FK "外部キー -> FeatureModel"
    }

    Attribute {
        string id PK "主キー"
        string name "属性名 (例: voltage)"
        string type "データ型 (String/Integer/Boolean/Double)"
        string default_value "デフォルト値"
        string feature_id FK "外部キー -> Feature"
    }

    Constraint {
        string id PK "主キー"
        string type "制約タイプ (Requires/Excludes)"
        string expression "制約の論理式"
        string source_feature_id FK "外部キー -> Feature (トリガー元)"
        string target_feature_id FK "外部キー -> Feature (制約対象)"
        string feature_model_id FK "外部キー -> FeatureModel"
    }

    %% ==========================================
    %% 3. Variant Description Model (VDM / 構成インスタンス)
    %% ==========================================
    VariantDescriptionModel {
        string id PK "主キー"
        string name "バリアント構成名 (例: US_Luxury_Car)"
        string configuration_space_id FK "外部キー -> ConfigurationSpace"
        string feature_model_id FK "外部キー -> FeatureModel"
    }

    FeatureSelection {
        string id PK "主キー"
        string vdm_id FK "外部キー -> VariantDescriptionModel"
        string feature_id FK "外部キー -> Feature"
        string state "選択状態 (Selected/Deselected/Unselected)"
    }

    AttributeValueSelection {
        string id PK "主キー"
        string vdm_id FK "外部キー -> VariantDescriptionModel"
        string attribute_id FK "外部キー -> Attribute"
        string value "決定された属性値 (個別値)"
    }

    %% ==========================================
    %% 4. Family Model (Solution Domain / 解決領域)
    %% ==========================================
    FamilyModel {
        string id PK "主キー"
        string name "ファミリーモデル名"
        string project_id FK "外部キー -> Project"
    }

    Asset {
        string id PK "主キー"
        string name "アセット識別名 (ファイルパス、要件IDなど)"
        string type "アセットタイプ (File/Requirement/TestCase)"
        string family_model_id FK "外部キー -> FamilyModel"
    }

    Restriction {
        string id PK "主キー"
        string expression "適用条件式 (例: LED_HEADLIGHTS == 'True')"
        string asset_id FK "外部キー -> Asset"
    }

    %% ==========================================
    %% リレーションシップの定義 (pure::variants スキーマ準拠)
    %% ==========================================
    Project ||--o{ FeatureModel : "フィーチャーモデルを管理"
    Project ||--o{ ConfigurationSpace : "構成範囲を定義"
    Project ||--o{ FamilyModel : "ソリューション資産を管理"

    FeatureModel ||--o{ Feature : "定義される"
    FeatureModel ||--o{ Constraint : "制約を適用"

    Feature ||--o{ Feature : "親子関係 (Tree)"
    Feature ||--o{ Attribute : "属性を持つ"
    
    Feature ||--o{ Constraint : "制約元"
    Feature ||--o{ Constraint : "制約先"

    ConfigurationSpace ||--o{ VariantDescriptionModel : "バリアント定義を含む"
    FeatureModel ||--o{ VariantDescriptionModel : "構成テンプレート元"

    VariantDescriptionModel ||--o{ FeatureSelection : "選択リスト"
    Feature ||--o{ FeatureSelection : "選択された要素"

    VariantDescriptionModel ||--o{ AttributeValueSelection : "値の割り当て"
    Attribute ||--o{ AttributeValueSelection : "割り当て対象"

    FamilyModel ||--o{ Asset : "資産を含む"
    Asset ||--o{ Restriction : "出力条件 (Inclusion logic)"
```

## Concept Overview

1. **Feature Model (Problem Domain)**:
   Describes what features can vary, and how they relate hierarchically (Mandatory, Optional, Or, Alternative) with logical constraints (Requires/Excludes).
2. **Variant Description Model (VDM - The Variant Case)**:
   A concrete variant specification containing selections (Selected/Deselected) and attribute values overriding defaults for a specific project target.
3. **Family Model (Solution Domain)**:
   Bridges the features (Problem Domain) to real assets (Source code, requirements, tests) via restriction rules (evaluated when resolving the variant).
