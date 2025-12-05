# 📍 Funcionalidade: Geolocalização para Cidadão e Coletor

---

# 🟦 a. Detalhamento das atividades desenvolvidas

## 🟩 1. Geolocalização no Fluxo do Cidadão

### **1.1. Adição de mapa interativo no formulário**

- Inclusão de mapa **Leaflet.js** na página de criação de resíduos.
- Clique no mapa define um ponto de coleta.
- Latitude e longitude são preenchidas automaticamente nos campos ocultos.

### **1.2. Atualização da View `residue_create`**

- Recebimento das coordenadas via POST.
- Salvamento correto no modelo `Residue`.
- Criação automática de `Collection` já contendo os dados de geolocalização.

---

## 🟧 2. Geolocalização no Fluxo do Coletor

### **2.1. Obtenção da localização do coletor (JS)**

O navegador tenta obter a posição do coletor e recarrega a página com:

```python
?lat=<valor>&lng=<valor>
```


### **2.2. Implementação do cálculo Haversine**

Fórmula adicionada ao backend para calcular:

- distância entre o coletor e cada coleta,
- em quilômetros,
- utilizada para ordenação.

### **2.3. Ordenação de coletas por proximidade**

As coletas passam a ser listadas em ordem crescente de distância.

### **2.4. Atualização do Template do Coletor**

- Exibição da distância em km.
- Link “Ver no mapa” abrindo no Google Maps.
- Tratamento quando a localização não está disponível.

---

## 🟫 3. Testes desenvolvidos

### **3.0. Commit relacionado aos testes**

| Mensagem do Commit | Link |
|--------------------|------|
| Refatorar testes para geolocalização, incluindo cálculos de distância e criação atômica de resíduos e coletas (#91) | https://github.com/ES2-UFPI/ReciclAI-grupo-5/commit/c7b1a24 |

### **3.1. Teste unitário da fórmula Haversine**

- Garante precisão dos cálculos.

### **3.2. Teste de integração — Fluxo do Cidadão**

Verifica:

- criação do resíduo,
- criação da coleta,
- salvamento correto das coordenadas.

### **3.3. Teste de integração — Fluxo do Coletor**

Testa:

- passagem dos parâmetros `lat` e `lng`,
- cálculo da distância,
- ordenação correta das coletas.

---

# 🟦 b. Indícios do desenvolvimento

### **📌 Issue**

| Issue | Link |
|-------|------|
| #91 – Implementar Funcionalidade de Geolocalização para Cidadão e Coletor | https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/91 |

---

### **📌 Commits**

| Mensagem do Commit | Link |
|--------------------|------|
| Adicionar links de geolocalização e melhorias na exibição de localização nas páginas de coleta e painel do coletor (#91) | https://github.com/ES2-UFPI/ReciclAI-grupo-5/commit/20ac769 |
| Melhorar a interface do painel do coletor com mensagens de localização (#91) | https://github.com/ES2-UFPI/ReciclAI-grupo-5/commit/e049850 |
| Atualizar exibição de localização e status nas páginas de coleta e painel do coletor, incluindo links para visualização no mapa (#91) | https://github.com/ES2-UFPI/ReciclAI-grupo-5/commit/3019f22 |
| Adicionar suporte à geolocalização nas funcionalidades de coleta e resíduos, incluindo campos de latitude e longitude, e melhorias na interface do usuário (#91) | https://github.com/ES2-UFPI/ReciclAI-grupo-5/commit/4511874 |
| Alteração de fields (#91) | https://github.com/ES2-UFPI/ReciclAI-grupo-5/commit/b650e9a |
| Adicionar funcionalidade de geolocalização ao painel do coletor e ao formulário de solicitação de coleta (#91) | https://github.com/ES2-UFPI/ReciclAI-grupo-5/commit/e437871 |
| Adicionar suporte à geolocalização na criação de resíduos e filtrar coletas disponíveis por coordenadas (#91) | https://github.com/ES2-UFPI/ReciclAI-grupo-5/commit/7624f51 |
| Adicionar campos de latitude e longitude ao modelo Collection e atualizar ResidueForm (#91) | https://github.com/ES2-UFPI/ReciclAI-grupo-5/commit/27446dc |

---

### **📌 Pull Request**

| Mensagem do Merge | Link |
|-------------------|------|
| Merge pull request #93 from ES2-UFPI/feat/geolocalizacao | https://github.com/ES2-UFPI/ReciclAI-grupo-5/commit/8eba84a |

---

# 🎯 Conclusão

Entre os próximos passos possíveis, destacam-se:

* **Conversão de latitude/longitude para endereço completo**
  (ex.: rua, número, bairro), permitindo exibição mais clara e compreensível para o usuário.

* **Exibição de um mapa contendo todas as coletas disponíveis**, incluindo distância relativa ao coletor para facilitar a tomada de decisão.

* **Cálculo de ETA (Estimated Time of Arrival)**
  com base na posição do coletor e na rota até o ponto de coleta.

---