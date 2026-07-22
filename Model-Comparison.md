# Model Comparison

The verifier depends only on `CandidateProvider`, not a vendor or model. Clean-v1 includes an explicit OpenAI-compatible chat-completions adapter configured by endpoint, exact model ID, optional API-key environment-variable name and timeout.

Leanstral is a comparison model: a smaller specialized model evaluated through the same adapter and identical context/schema/validation path. Its deployment endpoint and exact revision must be pinned in each experiment registry entry. No verifier behavior changes for Leanstral.

Model comparisons must hold constant task set, hardware, CPAchecker revision, prompt/agent roles, candidate bounds and provider-response schema. Record model revision, server/runtime revision, quantization, decoding parameters, response hash, latency and token counts when the provider exposes them.
