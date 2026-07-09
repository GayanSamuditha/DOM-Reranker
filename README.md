# DOM-Reranker
DOM-Rank is a fine-tuned, structure-aware reranker that prunes huge webpage DOM trees down to the handful of elements a browser agent actually needs — cutting context tokens 80%+ while keeping the true target element in the top-k, and proving it with a CI-gated eval harness and a downstream agent accuracy test.
