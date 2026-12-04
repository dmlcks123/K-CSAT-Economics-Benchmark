# Benchmark Results: Data Dictionary and Replication Guide

This document describes the public release of `benchmark_results.xlsx`. The workbook contains results under the default API configuration.

## 1. Workbook structure

| Worksheet | Description |
|---|---|
| default | Item-level data and individual LLM evaluation results (9,012 records; 23 columns). |
| summary | Overall performance aggregated by solver model (5 models; 21 columns). |

The released workbook contains only these two worksheets. The `summary` worksheet corresponds to the overall model-level aggregation (called `overall_summary` in the original analysis workflow). Generator–solver combinations can be reconstructed from the `default` worksheet.

## 2. Question and benchmark data (default)

| Column | Description |
|---|---|
| prob_id | Question identifier. |
| question | Question text in LaTeX format (called content_TEX in the original workflow). |
| fig | Figure indicator: 1 if a figure is present; blank otherwise. |
| category | Economics subject category. |
| prob_point | Point value of the original CSAT question. |
| answer | Correct answer. |
| economic_reasoning | Economic reasoning type: Conceptual Reasoning, Numerical Calculation, Comparative Statics Analysis, or Interpretation. |
| prompt_method | Question generation method: method1 (Situation Change) or method2 (Inverse Generation). |

## 3. Evaluation models and item-level results (default)

| Column | Description |
|---|---|
| bench_generator | Model family used to generate the benchmark questions. |
| bench_requested_model | Model requested through the solver API. |
| bench_status | Evaluation status. |
| bench_predicted_answer | Final answer extracted from the model response. |
| bench_correct | True for correct answers; False for incorrect answers, invalid formats, incomplete or unparseable responses, and overall timeouts. Communication, HTTP, client, cancellation, or input errors are represented by blank values and distinguished by status. |
| bench_response_text | Model response text as stored in the workbook. |

## 4. Response time, token usage, and cost (default)

| Column | Description |
|---|---|
| bench_elapsed_seconds | Total elapsed time from the initial request to completion, including retries and waiting (seconds). |
| bench_last_attempt_seconds | Duration of the last request attempt (seconds). |
| bench_attempts | Number of actual request attempts. |
| bench_input_tokens | Total input tokens. |
| bench_cached_input_tokens | Input tokens read from cache. |
| bench_output_tokens | Total billable output tokens. |
| bench_reasoning_tokens | Internal reasoning tokens included in output usage, where reported. |
| bench_total_tokens | Sum of input and billable output tokens. |
| bench_known_cost_usd | Sum of ascertainable request costs in USD, calculated from reported token usage and applicable published rates. |

## 5. Aggregate performance metrics (summary)

| Column | Description |
|---|---|
| provider | Solver model provider or family. |
| requested_model | Requested solver model identifier. |
| condition | Evaluation condition (default: default API settings). |
| input_file_count | Number of benchmark input files evaluated by the solver. |
| selected_rows | Total number of selected evaluation items. |
| attempted_rows | Number of items for which evaluation was attempted. |
| completed_rows | Number of items returning a valid answer, regardless of correctness. |
| correct_rows | Number of correct items. |
| incorrect_rows | Number of items scored as incorrect. |
| invalid_response_rows | Number of invalid responses, excluding overall timeouts. |
| scored_rows | Number of items with a determined correctness outcome. |
| accuracy_attempted | correct_rows / attempted_rows. |
| accuracy_scored | correct_rows / scored_rows. |
| timed_rows | Number of items included in response-time aggregation. |
| excluded_timeout_rows | Number of timeout items excluded from time aggregation. |
| correct_timed_rows | Number of correct items included in time aggregation. |
| total_seconds | Total elapsed response time, excluding timeouts (seconds). |
| mean_seconds | Mean elapsed response time, excluding timeouts (seconds). |
| speed_efficiency | correct_timed_rows / total_seconds (correct answers per second). |
| known_cost_usd | Sum of ascertainable costs (USD). |
| unknown_cost_rows | Number of items whose costs are wholly or partially unknown. |

## 6. Evaluation design and usage notes

- Cross-generator design: each of the four generator-specific benchmarks was solved by the other three participating generator model families and Solar Pro4. Self-generated questions were excluded from the corresponding solver evaluation.
- Pass@1 was used. Retries were permitted only for communication errors, not to improve incorrect answers.
- Overall timeouts were counted as incorrect for accuracy but excluded from total response time, average response time, and speed efficiency.
- Known costs represent only ascertainable costs, not necessarily the full incurred expenditure.
- The released workbook is a reduced version of the original experimental logs. It does not contain all validation metadata, raw API usage records, pricing records, retry policies, or cost-completeness flags. The supplied aggregate cost-completeness counts therefore cannot be fully reconstructed from the released item-level columns alone.

## 7. Replication of manuscript Table 1 and Appendix Table A1

Table 1 reports overall performance for the five solver models, using the released `summary` worksheet. Appendix Table A1 reports the 16 generator–solver combinations; the corresponding aggregate worksheet is not included in this release. To reconstruct it, group the `default` records by `bench_generator` and `bench_requested_model` and apply the same aggregation rules. Both tables use the default evaluation condition. Sort Table 1 by Overall Pass@1 in descending order.

| Manuscript metric | Variable or formula |
|---|---|
| Model / Solver Model | provider (with requested_model identifying the solver); use bench_requested_model for item-level grouping. |
| Benchmark (Generator) | bench_generator (Appendix Table A1 only). |
| Items | selected_rows |
| Error Rate | (excluded_timeout_rows + invalid_response_rows) / selected_rows |
| Overall Pass@1 | correct_rows / selected_rows |
| Valid-Response Pass@1 | correct_rows / (selected_rows − excluded_timeout_rows) |
| Known Cost (USD) | known_cost_usd |
| Total Response Time (sec) | total_seconds |
| Average Response Time (sec) | total_seconds / timed_rows |
| Cost Efficiency | (correct_rows / known_cost_usd) × 0.001 |
| Speed Efficiency | correct_timed_rows / total_seconds |

### Item-level aggregation rules

- selected_rows: count all records in the aggregation group.
- correct_rows: count records with bench_correct equal to True.
- excluded_timeout_rows: count records with bench_status equal to timeout.
- invalid_response_rows: count records with bench_status equal to invalid_answer (for this dataset).
- timed_rows: count non-timeout records eligible for time aggregation; correct_timed_rows counts correct records within that subset.
- total_seconds: sum bench_elapsed_seconds over the eligible non-timeout subset.
- known_cost_usd: sum bench_known_cost_usd, including ascertainable costs of timeout records if any.
- unknown_cost_rows: derived from the original cost-completeness flags; use the released summary values for model-level results. Exact generator-level counts cannot be recovered from the released columns alone.

Overall Pass@1 counts both timeouts and invalid answers as incorrect. Valid-Response Pass@1 excludes only timeouts from its denominator; invalid answers remain incorrect. Error Rate measures response failures and is distinct from the ordinary incorrect-answer rate (1 − Overall Pass@1). In the original experiment, nine Grok timeout records had missing estimated costs and zero known costs; 17 records in total had incomplete cost information, according to the original experiment documentation.

## 8. Fields available in the original workflow but omitted from this release

The original experimental documentation also describes numbers_match, llm_judge, original_prob_id, changed_context, human_judge, similarity, bench_input_file, bench_input_sheet, bench_provider, bench_condition, bench_returned_model, bench_effort_sent, bench_source_row, bench_error, bench_finish_reason, bench_response_id, bench_response_truncated_in_excel, bench_reasoning_requested, bench_reasoning_observed, bench_usage_complete, bench_usage_json, bench_cost_usd_estimate, bench_cost_complete, bench_price_json, bench_resume_count, and bench_policy_json. These are not columns in the released default worksheet. The original generator-level summary fields input_file and generator are also not included in the released summary worksheet.
