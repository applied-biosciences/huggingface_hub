---
title: "Repo Cards & Metadata Templates"
wiki_page_id: "page-repo-cards"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/huggingface\_hub/repocard.py](src/huggingface_hub/repocard.py)
- [src/huggingface\_hub/repocard\_data.py](src/huggingface_hub/repocard_data.py)
- [src/huggingface\_hub/templates/modelcard\_template.md](src/huggingface_hub/templates/modelcard_template.md)
- [src/huggingface\_hub/templates/datasetcard\_template.md](src/huggingface_hub/templates/datasetcard_template.md)
- [tests/test\_repocard.py](tests/test_repocard.py)
</details>

# Repo Cards & Metadata Templates

Repo Cards manage the documentation and metadata associated with Hugging Face Hub repositories. They consist of a YAML metadata block (frontmatter) and a Markdown body. This system allows you to programmatically read, update, and push repository information such as licenses, tags, and evaluation results.

Sources: [src/huggingface\_hub/repocard.py:32-60](src/huggingface\_hub/repocard.py#L32-L60), [src/huggingface\_hub/repocard\_data.py](src/huggingface\_hub/repocard\_data.py)

## Architecture and Components

The system follows an object-oriented structure where a base class handles generic repository card logic, while specialized subclasses manage models, datasets, and spaces.

### Class Hierarchy
The `RepoCard` class serves as the base for all card types. It manages the parsing of the YAML block using the `REGEX_YAML_BLOCK` regular expression.

```mermaid
classDiagram
    class RepoCard {
        +content: str
        +data: CardData
        +text: str
        +load(repo_id_or_path)
        +save(filepath)
        +push_to_hub(repo_id)
        +validate()
    }
    class ModelCard {
        +repo_type: str = "model"
    }
    class DatasetCard {
        +repo_type: str = "dataset"
    }
    class SpaceCard {
        +repo_type: str = "space"
    }
    RepoCard <|-- ModelCard
    RepoCard <|-- DatasetCard
    RepoCard <|-- SpaceCard
```

The diagram shows the inheritance structure of repository card classes.

Sources: [src/huggingface\_hub/repocard.py:36-50](src/huggingface\_hub/repocard.py#L36-L50), [src/huggingface\_hub/repocard.py:199-230](src/huggingface\_hub/repocard.py#L199-L230), [src/huggingface\_hub/repocard.py:277-300](src/huggingface\_hub/repocard.py#L277-L300)

### Metadata Management
The `CardData` class (and its specialized versions like `ModelCardData` and `DatasetCardData`) holds the structured metadata. It converts between Python dictionaries and YAML strings for Hub compatibility.

| Component | Description |
| :--- | :--- |
| `CardData` | Base class for metadata; handles generic tags and license info. |
| `ModelCardData` | Specialized metadata for models including `library_name` and `eval_results`. |
| `DatasetCardData` | Specialized metadata for datasets including `size_categories` and `task_ids`. |
| `EvalResult` | A dataclass representing model evaluation metrics on specific datasets. |

Sources: [src/huggingface\_hub/repocard\_data.py](src/huggingface\_hub/repocard\_data.py), [src/huggingface\_hub/repocard.py:37-39](src/huggingface\_hub/repocard.py#L37-L39)

## Data Flow: Loading and Saving

The system supports loading cards from local files or directly from the Hub. When loading, it separates the YAML frontmatter from the Markdown text.

```mermaid
flowchart TD
    A[Start Load] --> B{Local File?}
    B -- Yes --> C[Read local path]
    B -- No --> D[Download README.md from Hub]
    C --> E[Apply REGEX_YAML_BLOCK]
    D --> E
    E --> F[Parse YAML to dict]
    E --> G[Extract Markdown body]
    F --> H[Initialize CardData object]
    G --> I[Store as .text attribute]
    H --> J[Complete RepoCard object]
    I --> J
```

The flow represents the process of initializing a `RepoCard` from a file or repository ID.

Sources: [src/huggingface\_hub/repocard.py:107-148](src/huggingface\_hub/repocard.py#L107-L148), [src/huggingface\_hub/repocard.py:65-90](src/huggingface\_hub/repocard.py#L65-L90)

### Key Functions
- `metadata_load(local_path)`: Reads only the YAML metadata from a local file.
- `metadata_save(local_path, data)`: Overwrites the YAML metadata in a local file while attempting to preserve existing Markdown content and line endings.
- `metadata_update(repo_id, metadata)`: Fetches a card from the Hub, updates specific metadata fields, and pushes the changes back in a single commit.

Sources: [src/huggingface\_hub/repocard.py:371-395](src/huggingface\_hub/repocard.py#L371-L395), [src/huggingface\_hub/repocard.py:398-433](src/huggingface\_hub/repocard.py#L398-L433), [src/huggingface\_hub/repocard.py:530-580](src/huggingface\_hub/repocard.py#L530-L580)

## Templating System

Repo cards can be generated from Jinja2 templates. This allows you to create standardized documentation by filling in predefined fields.

### Template Components
Templates include placeholders for both structured metadata (`{{ card_data }}`) and descriptive text variables.

| Placeholder | Context | Source |
| :--- | :--- | :--- |
| `{{ card_data }}` | Injected YAML frontmatter | [modelcard_template.md:5](modelcard_template.md#L5) |
| `{{ model_id }}` | The unique identifier of the model | [modelcard_template.md:8](modelcard_template.md#L8) |
| `{{ pretty_name }}` | The human-readable name of a dataset | [datasetcard_template.md:8](datasetcard_template.md#L8) |
| `{{ license }}` | The legal license (e.g., mit, apache-2.0) | [modelcard_template.md:21](modelcard_template.md#L21) |

Sources: [src/huggingface\_hub/templates/modelcard\_template.md](src/huggingface\_hub/templates/modelcard\_template.md), [src/huggingface\_hub/templates/datasetcard\_template.md](src/huggingface\_hub/templates/datasetcard\_template.md)

### Usage Flow
The `from_template` method facilitates the creation of a card from these templates.

```mermaid
sequenceDiagram
    participant User
    participant RepoCard
    participant Jinja2
    User->>RepoCard: from_template(card_data, **kwargs)
    RepoCard->>Jinja2: Load default or custom template file
    RepoCard->>RepoCard: card_data.to_yaml()
    RepoCard->>Jinja2: render(card_data=yaml, **kwargs)
    Jinja2-->>RepoCard: Markdown String
    RepoCard-->>User: RepoCard Object
```

This diagram illustrates the sequence of rendering a card from a Jinja2 template.

Sources: [src/huggingface\_hub/repocard.py:183-228](src/huggingface\_hub/repocard.py#L183-L228), [tests/test\_repocard.py:378-400](tests/test\_repocard.py#L378-L400)

## Evaluation Results Metadata

`ModelCard` objects support a specialized `model-index` metadata field for tracking evaluation metrics. This is managed via the `EvalResult` structure.

```python
# Metadata representation of evaluation results
model_index = [
    {
        "name": "Model Name",
        "results": [
            {
                "task": {"type": "text-classification", "name": "Text Classification"},
                "dataset": {"name": "Dataset", "type": "id", "split": "test"},
                "metrics": [{"type": "accuracy", "value": 0.95, "name": "Accuracy"}]
            }
        ]
    }
]
```

Sources: [src/huggingface\_hub/repocard.py:436-527](src/huggingface\_hub/repocard.py#L436-L527), [tests/test\_repocard.py:80-100](tests/test\_repocard.py#L80-L100)

The `metadata_eval_result` function provides a helper to construct this complex dictionary structure programmatically, ensuring compatibility with the Hub's evaluation leaderboard.

Sources: [src/huggingface\_hub/repocard.py:436-455](src/huggingface\_hub/repocard.py#L436-L455)

## Conclusion

The Repo Cards & Metadata Templates system provides a robust programmatic interface for managing repository documentation. By combining YAML metadata with Markdown templates and validation logic, it ensures that repository information remains structured, searchable, and standardized across the Hugging Face Hub.
