# evidence-appraisal-pipeline
AWS pipeline that retrieves biomedical papers, extracts evidence with Bedrock LLMs, and checks them against hand labels. It compares a PyTorch triage model with an LLM on accuracy and cost, and tests vitamin D and mortality findings for robustness with NHANES data.

## Objective
Build an evidence-appraisal pipeline and evaluate it honestly:
1. **Retrieval (RAG):** find relevant papers from the PubMed Central open-access corpus.
2. **Extraction:** pull structured study details with a Bedrock LLM, scored against hand labels.
3. **Triage baseline:** train a PyTorch classifier and compare it with the LLM on accuracy and cost.
4. **Robustness:** check a published causal claim (vitamin D and all-cause mortality, TBD) against NHANES with linked mortality data, including sensitivity analyses.
