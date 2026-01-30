
# Transformer Architecture & Attention Mechanism

## 1. Explanation: Tokens, Attention, and Blocks

Large Language Models process text by first converting raw input into **Tokens**, which are the fundamental units of meaning (ranging from whole words to partial characters). These tokens are mapped to high-dimensional numerical vectors called embeddings. These vectors enter a stack of **Transformer Blocks**, which act as the computational layers of the model. As data passes through these stacked blocks, the model progressively refines its understanding of the text's semantic structure.

Inside every Transformer block, the core engine is the **Attention** mechanism (specifically Self-Attention). Attention allows the model to process the entire sequence simultaneously, assigning different "weights" to different tokens to determine their relationship to one another (for example, understanding that "it" refers to "the robot" and not "the street"). This context-aware information is then processed by a **Feed-Forward Network**, allowing the model to weigh facts and associations. Finally, the processed data exits the stack to predict the probability distribution of the next possible token.

## 2. Architecture Diagram

The following flow illustrates the path from input to output:

```mermaid
flowchart TD
    %% Define Styles
    classDef input fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef process fill:#fff9c4,stroke:#fbc02d,stroke-width:2px;
    classDef block fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,stroke-dasharray: 5 5;
    classDef output fill:#ffebee,stroke:#c62828,stroke-width:2px;

    %% Nodes
    Input([Input Text: <br/>'The cat sat on']) --> Tokenizer[Tokenization]
    Tokenizer --> Embeddings[Embeddings & <br/>Positional Encoding]

    %% The Transformer Stack Subgraph
    subgraph TransformerStack [Transformer Layers]
        direction TB
        
        Embeddings --> Layer1
        
        subgraph Layer1 [Transformer Block 1]
            Attn1[Self-Attention <br/>Mechanism] --> FF1[Feed-Forward <br/>Network]
        end
        
        Layer1 --> Middle[... Stacked Layers ...]
        
        Middle --> LayerN
        
        subgraph LayerN [Transformer Block N]
            AttnN[Self-Attention <br/>Mechanism] --> FFN[Feed-Forward <br/>Network]
        end
    end

    %% Output
    LayerN --> Head[Output Head <br/> Softmax]
    Head --> Result([Predicted Output: <br/>'the' mat])

    %% Apply Styles
    class Input,Result input;
    class Tokenizer,Embeddings,Head process;
    class Layer1,LayerN,Middle block;
```

---
