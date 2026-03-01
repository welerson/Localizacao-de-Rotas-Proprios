# Ache o Próprio — GCMBH (Netlify + Firebase)

Sistema minimalista para localizar **próprios municipais** por **código** ou por **bairro**:
- Mapa inicia **vazio**.
- Ao buscar pelo **código**, destaca **uma bolinha piscando** no próprio selecionado.
- Ao buscar pelo **bairro**, coloca **vários pontos** daquele bairro no mapa.
- Mostra **sua posição** (agente) em tempo real.
- No popup do ponto há botões para abrir **Waze** e **Google Maps** com a rota **da sua posição** até o próprio.

## Arquitetura
- **Netlify**: hospedagem estática.
- **Leaflet**: mapa (OpenStreetMap).
- **Firebase Firestore**: coleção `proprios` (documentos por **código**).
- **Geocodificação**: Nominatim (OpenStreetMap) somente como fallback.

## Estrutura da coleção (`proprios`)
Documento (ID = código):
{
  "codigo": "2602",
  "nome": "GUARDA CIVIL MUNICIPAL DE BELO HORIZONTE",
  "tipo_log": "AVE",
  "logradouro": "DOS ANDRADAS",
  "numero": "915",
  "bairro": "Centro",
  "bairro_lower": "centro",
  "regional": "CENTRO-SUL",
  "lat": -19.920000,
  "lng": -43.937000,
  "endereco": "AVE DOS ANDRADAS 915 - Centro"
}

`bairro_lower` é o bairro em minúsculas para busca (ex.: "venda nova", "centro").

## Regras (somente leitura)
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /proprios/{doc} {
      allow read: if true;
      allow write: if false;
    }
  }
}

## Passo a passo
1. Crie projeto Firebase e ative **Firestore**.
2. Copie a config Web do Firebase para `index.html`.
3. Crie a coleção **proprios** e documentos (ID = código).
4. Publique no **Netlify** (drag & drop).
