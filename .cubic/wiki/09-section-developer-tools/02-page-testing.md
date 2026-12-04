---
title: "Testing Strategy & VCR Cassettes"
wiki_page_id: "page-testing"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CONTRIBUTING.md](CONTRIBUTING.md)
- [tests/test_hf_api.py](tests/test_hf_api.py)
- [tests/test_cli.py](tests/test_cli.py)
- [src/huggingface_hub/inference/_providers/new_provider.md](src/huggingface_hub/inference/_providers/new_provider.md)
- [tests/testing_constants.py](tests/testing_constants.py)
- [tests/cassettes/TestSpaceAPIProduction.test_pause_and_restart_space.yaml](tests/cassettes/TestSpaceAPIProduction.test_pause_and_restart_space.yaml)
- [tests/test_eval_results.py](tests/test_eval_results.py)
</details>

# Testing Strategy & VCR Cassettes

The testing strategy in `huggingface_hub` provides a robust validation framework for the Python client and CLI. It combines unit tests, integration tests against staging/production environments, and mocked service interactions. The system categorizes tests into specialized suites to optimize Continuous Integration (CI) performance and handle external dependencies like Git LFS and the Xet storage backend.

Sources: [CONTRIBUTING.md:160-165](CONTRIBUTING.md#L160-L165), [tests/test_hf_api.py:1-50](tests/test_hf_api.py#L1-L50)

## Test Suites and Markers

The project uses `pytest` markers to organize tests into distinct suites. Every test belongs to exactly one suite to ensure consistent execution in CI across Ubuntu and Windows environments.

### Primary Test Categories

| Marker | Description | Behavior |
| :--- | :--- | :--- |
| `api` | Default suite | Covers repository CRUD, discussions, collections, settings, and CLI output. |
| `transfer` | File transfer logic | Covers LFS upload, HTTP download, and streaming. Runs twice: with and without `hf_xet`. |
| `inference` | Inference services | Covers `InferenceClient`, providers, and type definitions. |
| `xet` | Xet-specific | Requires the `hf_xet` extension. Skips if not installed. |
| `no_xet` | Legacy behavior | Specifically tests logic without `hf_xet`. Skips if installed. |

Sources: [CONTRIBUTING.md:173-195](CONTRIBUTING.md#L173-L195)

### Marker Flow Logic

CI jobs use marker logic to filter tests. The following diagram illustrates how tests are routed to specific CI jobs based on their markers.

```mermaid
flowchart TD
    Start[Run Pytest] --> Marker{Marker?}
    Marker -- No Marker --> API[API Job]
    Marker -- @pytest.mark.inference --> INF[Inference Job]
    Marker -- @pytest.mark.transfer --> XET_CHECK{Xet Installed?}
    XET_CHECK -- Yes --> XET_YES[Transfer Job - hf_xet enabled]
    XET_CHECK -- No --> XET_NO[Transfer Job - no hf_xet]
    Marker -- @pytest.mark.xet --> REQ_XET[Requires hf_xet]
    Marker -- @pytest.mark.vcr --> VCR[VCR Recording/Replay]
```

The diagram shows the conditional routing of tests based on project markers. 
Sources: [CONTRIBUTING.md:197-205](CONTRIBUTING.md#L197-L205), [tests/test_hf_api.py:1001-1005](tests/test_hf_api.py#L1001-L1005)

## VCR Cassette Strategy

VCR cassettes record HTTP interactions to allow tests to run without making actual network requests to production endpoints. This is critical for testing the Space API and Inference API where staging environments may not perfectly mirror production behavior.

### Purpose of Cassettes
Cassettes act as a "replay" mechanism. During the first run (recording mode), real requests are sent, and the responses are saved to `.yaml` files in `tests/cassettes/`. Subsequent runs use these files to simulate the server response.

Sources: [tests/test_hf_api.py:1367-1375](tests/test_hf_api.py#L1367-L1375), [tests/cassettes/TestSpaceAPIProduction.test_pause_and_restart_space.yaml](tests/cassettes/TestSpaceAPIProduction.test_pause_and_restart_space.yaml)

### Recording VCR Cassettes
You must follow specific steps to record new cassettes for new providers or features.

1.  **Set Authentication**: Use a valid token via the `HF_INFERENCE_TEST_TOKEN` environment variable.
2.  **Run Specific Test**: Execute the target test with the `-k` filter.
3.  **Commit Files**: Add the generated `.yaml` files to your Pull Request.

Sources: [src/huggingface_hub/inference/_providers/new_provider.md:111-135](src/huggingface_hub/inference/_providers/new_provider.md#L111-L135)

### Handling Sensitive Data
Cassette files contain response headers, bodies, and request details. The project policy requires removing personal tokens from recorded VCR files before committing.

Sources: [tests/test_hf_api.py:1385-1390](tests/test_hf_api.py#L1385-L1390), [tests/cassettes/InferenceApiTest.test_inference_missing_input.yaml](tests/cassettes/InferenceApiTest.test_inference_missing_input.yaml)

## Mocking Strategy

For CLI and low-level API testing, the project relies on the `unittest.mock` library. This avoids unnecessary network overhead and allows for testing error states.

### CLI Mocking
CLI tests typically patch `get_hf_api` to return a `Mock` object. This prevents the CLI from making real Hub calls while verifying that the CLI correctly parses arguments and passes them to the API methods.

```python
with patch("huggingface_hub.cli.repos.get_hf_api") as api_cls:
    api = api_cls.return_value
    api.create_repo.return_value = Mock(repo_id="user/my-space")
    result = runner.invoke(app, ["repos", "create", "my-space", "--type", "space"])
```

Sources: [tests/test_cli.py:590-605](tests/test_cli.py#L590-L605)

### API Component Mocking
Complex operations, such as the Xet upload pipeline, are mocked using a `pipeline_mock` to capture the `CommitOperation` list passed to the internal engine.

Sources: [tests/test_hf_api.py:1260-1280](tests/test_hf_api.py#L1260-L1280)

## Testing Constants and Fixtures

Tests utilize a centralized set of constants and fixtures to maintain consistency across the suite.

### Global Testing Constants
Values such as `TOKEN`, `USER`, and `ENDPOINT_STAGING` are imported from `testing_constants.py`.

| Constant | Description |
| :--- | :--- |
| `DUMMY_MODEL_ID` | A standard repository ID for read tests. |
| `ENDPOINT_STAGING` | URL for the Hub staging environment. |
| `ENDPOINT_PRODUCTION` | URL for the live Hub production environment. |

Sources: [tests/testing_constants.py](tests/testing_constants.py), [tests/test_hf_api.py:80-95](tests/test_hf_api.py#L80-L95)

### The RepoFactory Fixture
The `repo_factory` fixture allows tests to dynamically create and delete temporary repositories on the Hub (usually staging).

```python
def test_create_repo(api: HfApi, repo_factory: RepoFactory):
    repo_url = repo_factory(private=True)
    assert api.repo_exists(repo_url.repo_id)
```

Sources: [tests/test_hf_api.py:100-110](tests/test_hf_api.py#L100-L110), [tests/conftest.py](tests/conftest.py)

## Integration with Production

While most tests target staging, certain features like Space Hardware or specific Inference Providers are only available in production. These tests are marked with `@pytest.mark.production` and typically use VCR cassettes to avoid flakiness and cost.

Sources: [tests/test_hf_api.py:1367-1370](tests/test_hf_api.py#L1367-L1370), [tests/test_cli.py:1050-1060](tests/test_cli.py#L1050-L1060)

## Conclusion

The `huggingface_hub` testing strategy balances safety and speed through rigorous suite categorization and extensive use of VCR cassettes. By mocking the CLI and using a staging factory for the API, the project ensures that code changes are validated against realistic scenarios while maintaining a manageable CI footprint.

Sources: [CONTRIBUTING.md:160-205](CONTRIBUTING.md#L160-L205), [tests/test_hf_api.py:1-100](tests/test_hf_api.py#L1-L100)
