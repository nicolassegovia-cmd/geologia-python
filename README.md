# geologia-python
01-matriz-correlacao/matriz_correlacao.py
#biliotecas necessárias
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt

# 1️⃣ Carrega a planilha (mude para o seu arquivo)
arquivo = "C:/Users/Usuário/Códigos Python/Diagramas Geoquimicos/Resultados senai.xlsx"
df = pd.read_excel(arquivo, sheet_name='Dados_Correlacao', header=0, decimal=',')

# 2️⃣ Define os óxidos que serão analisados - confere se são os mesmos dos seus
oxidos = ["SiO2", "Al2O3", "Fe2O3", "CaO", "MgO", "Na2O", "K2O", "CuO", "Cl"]

# 3️⃣ OPÇÃO 1: MATRIZ GERAL (TODAS AS AMOSTRAS JUNTAS)
print("🔍 MATRIZ DE CORRELAÇÃO GERAL (TODAS AS LITOLOGIAS)")
print("="*60)

# Remove linhas com NaNs dos óxidos
dados_gerais = df[oxidos].dropna()

# Define limite de variância
limite_variancia = 1e-6

# Verifica variâncias
variancias_gerais = dados_gerais.var()
colunas_validas_gerais = variancias_gerais[variancias_gerais > limite_variancia].index.tolist()

if len(colunas_validas_gerais) >= 2:
    dados_filtrados_gerais = dados_gerais[colunas_validas_gerais]
    matriz_corr_geral = dados_filtrados_gerais.corr(method='pearson')
    
    print(matriz_corr_geral.round(3))
    
    # Plota o heatmap geral
    plt.figure(figsize=(10, 8))
    sns.heatmap(matriz_corr_geral, annot=True, cmap="coolwarm", fmt=".3f", 
                vmin=-1, vmax=1, square=True)
    plt.title("Matriz de Correlação Geral - Todas as Litologias")
    plt.tight_layout()
    plt.savefig("matriz_correlacao_geral.png", dpi=300, bbox_inches='tight')
    plt.show()
    
    # Salva em Excel
    matriz_corr_geral.to_excel("matriz_correlacao_geral.xlsx")
    print("✅ Matriz geral salva!")

print("\n" + "="*60)

# 4️⃣ OPÇÃO 2: MATRIZ COMPARATIVA POR LITOLOGIA
print("🔍 MATRIZ COMPARATIVA POR LITOLOGIA")
print("="*60)

# Agrupa os dados por litologia
grupos = df.groupby("Classificação")
litologias_disponiveis = list(grupos.groups.keys())

# Dicionário para armazenar todas as matrizes
todas_matrizes = {}

# Para cada litologia, calcula a matriz
for nome_litologia, grupo in grupos:
    print(f"\n📌 Processando: {nome_litologia}")
    
    # Dados da litologia atual
    dados = grupo[oxidos].dropna()
    
    if dados.empty:
        print(f"⚠️ Nenhum dado válido para {nome_litologia}")
        continue
    
    # Verifica variâncias
    variancias = dados.var()
    colunas_validas = variancias[variancias > limite_variancia].index.tolist()
    
    if len(colunas_validas) < 2:
        print(f"⚠️ Variância insuficiente para {nome_litologia}")
        continue
    
    # Calcula matriz de correlação
    dados_filtrados = dados[colunas_validas]
    matriz_corr = dados_filtrados.corr(method='pearson')
    
    # Armazena no dicionário
    todas_matrizes[nome_litologia] = matriz_corr
    print(f"✅ Matriz calculada para {nome_litologia} ({len(dados)} amostras)")

# 5️⃣ VISUALIZAÇÃO COMPARATIVA
if todas_matrizes:
    # Determina todos os óxidos presentes em pelo menos uma litologia
    todos_oxidos_presentes = set()
    for matriz in todas_matrizes.values():
        todos_oxidos_presentes.update(matriz.columns)
    todos_oxidos_presentes = sorted(list(todos_oxidos_presentes))
    
    # Cria subplot para comparação
    n_litologias = len(todas_matrizes)
    cols = min(3, n_litologias)  # máximo 3 colunas
    rows = (n_litologias + cols - 1) // cols
    
    fig, axes = plt.subplots(rows, cols, figsize=(5*cols, 4*rows))
    if n_litologias == 1:
        axes = [axes]
    elif rows == 1:
        axes = [axes] if cols == 1 else axes
    else:
        axes = axes.flatten()
    
    for i, (nome_lit, matriz) in enumerate(todas_matrizes.items()):
        ax = axes[i] if n_litologias > 1 else axes[0]
        
        sns.heatmap(matriz, annot=True, cmap="coolwarm", fmt=".2f", 
                   vmin=-1, vmax=1, ax=ax, square=True)
        ax.set_title(f"{nome_lit}\n({len(matriz)} óxidos)")
        
    # Remove eixos vazios
    for j in range(i+1, len(axes)):
        fig.delaxes(axes[j])
    
    plt.tight_layout()
    plt.savefig("comparacao_matrizes_litologias.png", dpi=300, bbox_inches='tight')
    plt.show()

# 6️⃣ SALVA TODAS AS MATRIZES EM UM ÚNICO EXCEL
if todas_matrizes:
    with pd.ExcelWriter("todas_matrizes_correlacao.xlsx") as writer:
        # Salva matriz geral
        if 'matriz_corr_geral' in locals():
            matriz_corr_geral.to_excel(writer, sheet_name='Geral')
        
        # Salva cada matriz individual
        for nome_lit, matriz in todas_matrizes.items():
            # Limita o nome da aba a 31 caracteres (limite do Excel)
            nome_aba = nome_lit[:31] if len(nome_lit) > 31 else nome_lit
            matriz.to_excel(writer, sheet_name=nome_aba)
    
    print(f"\n✅ Todas as matrizes salvas em 'todas_matrizes_correlacao.xlsx'")
    print(f"📊 Litologias processadas: {len(todas_matrizes)}")
    for nome in todas_matrizes.keys():
        print(f"   • {nome}")

# 7️⃣ RESUMO ESTATÍSTICO
print(f"\n📈 RESUMO ESTATÍSTICO")
print("="*40)
print(f"Total de amostras: {len(df)}")
print(f"Litologias encontradas: {len(litologias_disponiveis)}")
print(f"Óxidos analisados: {len(oxidos)}")
print(f"Matrizes geradas: {len(todas_matrizes)}")

if todas_matrizes:
    # Encontra correlações mais fortes
    print(f"\n🔥 CORRELAÇÕES MAIS FORTES POR LITOLOGIA:")
    for nome_lit, matriz in todas_matrizes.items():
        # Remove diagonal e valores duplicados
        mask = np.triu(np.ones_like(matriz, dtype=bool), k=1)
        correlacoes = matriz.where(mask).stack().abs().sort_values(ascending=False)
        
        if not correlacoes.empty:
            maior_corr = correlacoes.iloc[0]
            par = correlacoes.index[0]
            print(f"   • {nome_lit}: {par[0]} vs {par[1]} = {maior_corr:.3f}")
--------------------------------------------------- Código triângulo ternário ----------------------------------------
!pip install python-ternary  (coloca isso em uma célula a parte)

(e daqui pra baixo em outra)
import pandas as pd
import plotly.graph_objects as go
import plotly.io as pio
pio.renderers.default = "notebook_connected"

# 1️⃣ Carregar a planilha Excel
arquivo_excel = "C:/Users/Usuário/Códigos Python/Diagramas Geoquimicos/DadosTriangulocomposição.xlsx"
df = pd.read_excel(arquivo_excel)

# 2️⃣ Selecionar as colunas necessárias (incluindo a classificação)
colunas = ["SiO2", "CaO", "MgO", "Al2O3", "Fe2O3", "TiO2", "Classificação"]
df = df[colunas]

# 3️⃣ Criar colunas combinadas
df["CaO+MgO"] = df["CaO"] + df["MgO"]
df["R2O3"] = df["Al2O3"] + df["Fe2O3"] + df["TiO2"]

# 4️⃣ Normalizar para 100%
df["Soma"] = df["SiO2"] + df["CaO+MgO"] + df["R2O3"]
df["SiO2"] = df["SiO2"] / df["Soma"] * 100
df["CaO+MgO"] = df["CaO+MgO"] / df["Soma"] * 100
df["R2O3"] = df["R2O3"] / df["Soma"] * 100

# 5️⃣ Criar a figura
fig = go.Figure()

# 6️⃣ Adicionar as amostras por categoria com cores diferentes
cores = {
    "folhelhos": "blue",
    "marga": "green",
    "calcario": "red",
    "cucuruto - calcario": "purple"
}

for classe, grupo in df.groupby("Classificação"):
    fig.add_trace(go.Scatterternary(
        a=grupo["SiO2"],
        b=grupo["CaO+MgO"],
        c=grupo["R2O3"],
        mode='markers',
        marker=dict(size=8, color=cores.get(classe, "gray"), symbol="circle"),
        name=classe
    ))

# 7️⃣ Adicionar linhas pontilhadas nos 50% de cada eixo
linestyle = dict(color='gray', dash='dot', width=1.5)

# Linha horizontal (50% CaO+MgO)
fig.add_trace(go.Scatterternary(
    a=[0, 50],
    b=[50, 0],
    c=[50, 50],
    mode='lines',
    line=linestyle,
    showlegend=False
))

# Linha vertical (50% R2O3)
fig.add_trace(go.Scatterternary(
    a=[50, 0],
    b=[50, 50],
    c=[0, 50],
    mode='lines',
    line=linestyle,
    showlegend=False
))

# Linha inclinada (50% SiO2)
fig.add_trace(go.Scatterternary(
    a=[50, 50],
    b=[0, 50],
    c=[50, 0],
    mode='lines',
    line=linestyle,
    showlegend=False
))

# 8️⃣ Layout do gráfico com legenda mais próxima
fig.update_layout(
    ternary=dict(
        sum=100,
        aaxis=dict(title="SiO₂", min=0, tickvals=[0, 20, 40, 60, 80, 100]),
        baxis=dict(title="CaO + MgO", min=0, tickvals=[0, 20, 40, 60, 80, 100]),
        caxis=dict(title="R₂O₃ (Al₂O₃ + Fe₂O₃ + TiO₂)", min=0, tickvals=[0, 20, 40, 60, 80, 100]),
    ),
    legend=dict(
        x=0.8,  # Ajuste horizontal da legenda
        y=1.0,
        xanchor="left",
        bgcolor="rgba(255,255,255,0.5)",  # Fundo semi-transparente
        bordercolor="gray",
        borderwidth=1
    ),
    margin=dict(l=50, r=50, t=50, b=50),  # Redução das margens
    legend_title="Classificação",
    #title="Diagrama Ternário por Classificação"
)

# 9️⃣ Mostrar o gráfico
fig.show()
02-diagrama-ternario-composicao-quimica
import pandas as pd
import plotly.graph_objects as go
import plotly.io as pio
pio.renderers.default = "notebook_connected"

# 1️⃣ Carregar a planilha Excel
arquivo_excel = "C:/testejupyter/AMOSTRAS final (7) (1).xlsx"
df = pd.read_excel(arquivo_excel, sheet_name='Planilha11', header=0, decimal=',')

# 2️⃣ Selecionar as colunas necessárias (incluindo a classificação)
colunas = ["SiO2", "CaO", "MgO", "Al2O3", "Fe2O3", "TiO2", "Classificação"]
df = df[colunas]
print(df)

# 3️⃣ Criar colunas combinadas
df["CaO+MgO"] = df["CaO"] + df["MgO"]
df["R2O3"] = df["Al2O3"] + df["Fe2O3"] + df["TiO2"]

# 4️⃣ Normalizar para 100%
df["Soma"] = df["SiO2"] + df["CaO+MgO"] + df["R2O3"]
df["SiO2"] = df["SiO2"] / df["Soma"] * 100
df["CaO+MgO"] = df["CaO+MgO"] / df["Soma"] * 100
df["R2O3"] = df["R2O3"] / df["Soma"] * 100

# 5️⃣ Criar a figura
fig = go.Figure()

# 6️⃣ Adicionar as amostras por categoria com cores diferentes
cores = {
    "Folhelhos": "blue",
    "Calcário rítmico": "green",
    "Calcario": "red",
    "Calcario bandado": "purple",
    "Ritmito": "yellow",
    "Ritmito/ Folhelho": "black"
    
}

for classe, grupo in df.groupby("Classificação"):
    fig.add_trace(go.Scatterternary(
        a=grupo["SiO2"],
        b=grupo["CaO+MgO"],
        c=grupo["R2O3"],
        mode='markers',
        marker=dict(size=8, color=cores.get(classe, "gray"), symbol="circle"),
        name=classe
    ))

# 7️⃣ Adicionar linhas pontilhadas nos 50% de cada eixo
linestyle = dict(color='gray', dash='dot', width=1.5)

# Linha horizontal (50% CaO+MgO)
fig.add_trace(go.Scatterternary(
    a=[0, 50],
    b=[50, 0],
    c=[50, 50],
    mode='lines',
    line=linestyle,
    showlegend=False
))

# Linha vertical (50% R2O3)
fig.add_trace(go.Scatterternary(
    a=[50, 0],
    b=[50, 50],
    c=[0, 50],
    mode='lines',
    line=linestyle,
    showlegend=False
))

# Linha inclinada (50% SiO2)
fig.add_trace(go.Scatterternary(
    a=[50, 50],
    b=[0, 50],
    c=[50, 0],
    mode='lines',
    line=linestyle,
    showlegend=False
))

# 8️⃣ Layout do gráfico com legenda mais próxima
fig.update_layout(
    ternary=dict(
        sum=100,
        aaxis=dict(title="SiO₂", min=0, tickvals=[0, 20, 40, 60, 80, 100]),
        baxis=dict(title="CaO + MgO", min=0, tickvals=[0, 20, 40, 60, 80, 100]),
        caxis=dict(title="R₂O₃ (Al₂O₃ + Fe₂O₃ + TiO₂)", min=0, tickvals=[0, 20, 40, 60, 80, 100]),
    ),
    legend=dict(
        x=0.8,  # Ajuste horizontal da legenda
        y=1.0,
        xanchor="left",
        bgcolor="rgba(255,255,255,0.5)",  # Fundo semi-transparente
        bordercolor="gray",
        borderwidth=1
    ),
    margin=dict(l=50, r=50, t=50, b=50),  # Redução das margens
    legend_title="Classificação",
    #title="Diagrama Ternário por Classificação"
)

# 9️⃣ Mostrar o gráfico
fig.show()
