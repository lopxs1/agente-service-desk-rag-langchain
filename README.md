# Agente de Service Desk com Triagem Estruturada e RAG

Projeto desenvolvido em Python utilizando **LangChain** e **Google Gemini** para automatizar a triagem de solicitações internas de Service Desk e consultar políticas corporativas em PDF por meio de **RAG (Retrieval-Augmented Generation)**.

## Funcionalidades

- **Triagem com Saída Estruturada (Pydantic):** classifica automaticamente a mensagem do usuário em `AUTO_RESOLVER`, `PEDIR_INFO` ou `ABRIR_CHAMADO`, define o nível de urgência (`BAIXA`, `MEDIA`, `ALTA`) e lista eventuais campos faltantes.
- **Ingestão e Indexação de Documentos (RAG):** carrega documentos PDF com `PyMuPDFLoader`, realiza o particionamento em *chunks* (`RecursiveCharacterTextSplitter`), gera *embeddings* com `GoogleGenerativeAIEmbeddings` e indexa os vetores em memória com **FAISS**.
- **Recuperação Semântica:** busca trechos relevantes nas políticas internas usando `similarity_score_threshold`.

## Tecnologias Utilizadas

- Python 3
- LangChain (`langchain`, `langchain-google-genai`, `langchain-community`, `langchain-text-splitters`)
- Google Gemini (`gemini-2.5-flash` e `models/gemini-embedding-001`)
- Pydantic
- FAISS (`faiss-cpu`)
- PyMuPDF (`pymupdf`)

## Como Executar

1. Abra o notebook no **Google Colab**.
2. Configure a chave de API do Gemini nos *Secrets* do Colab com o nome `Gemini_API_Key`.
3. Faça upload dos PDFs de políticas corporativas no diretório `/content/`.
4. Execute as células em ordem.
