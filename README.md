# Nederlandse Mosselveiling Traceability API

- **Base URL:** https://nmv.pefa.com/
- **Authentication:** Bearer token (JWT) obtained from the Token endpoint
- **Traceability XML/XSD:** https://github.com/pefa-dev/fish-traceability

## Workflow

1. Call `POST /api/traceability/token` with your credentials.
2. Call `GET /api/traceability/traceabilityxml` with `Authorization: Bearer {{BearerToken}}`.

---

## 1. Token

Authenticates a user and returns a JWT bearer token.

**Request**

`POST {{baseUrl}}/api/traceability/token`

Body (JSON):

```json
{
  "userName": "<userName>",
  "password": "<password>"
}
```

| Field    | Type   | Description       |
|----------|--------|-------------------|
| userName | string | Account user name |
| password | string | Account password  |

**Response: 200 OK**

```json
{
  "id": "1234",
  "auth_token": "<JWT>",
  "expires_in": 14400,
  "version": "2.6.14"
}
```

| Field      | Type    | Description                                 |
|------------|---------|---------------------------------------------|
| id         | string  | Identifier of the authenticated account     |
| auth_token | string  | JWT to send as a Bearer token               |
| expires_in | integer | Token lifetime in seconds (14400 = 4 hours) |
| version    | string  | API version                                 |

---

## 2. TraceabilityXml

Returns traceability data for a lot (partij) as XML.

**Request**

`GET {{baseUrl}}/api/traceability/traceabilityxml?partijnummer=1150&jaar=2026`

Authorization: `Bearer {{BearerToken}}`

| Query parameter | Type    | Example | Description        |
|-----------------|---------|---------|--------------------|
| partijnummer    | integer | 1150    | Lot (batch) number |
| jaar            | integer | 2026    | Year               |

**Response: 200 OK** (`application/xml`)

```xml
<?xml version="1.0" encoding="utf-8"?>
<Traceabilities xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <Traceability>
    <IdentificationNumber>MOS-2026-001150</IdentificationNumber>
    <LotProvenance>Auction</LotProvenance>
    <Lots>
      <Lot>
        <OriginEU>true</OriginEU>
        <FishingTripNumber />
        <Vessel />
        <VesselName />
        <ProducerRegistration>NL12345678B09</ProducerRegistration>
        <ProducerName>Demo Kweker B.V.</ProducerName>
        <SpeciesFAO>MUS</SpeciesFAO>
        <SpeciesScientificName>Mytilus edulis</SpeciesScientificName>
        <CatchProductionArea>27.4</CatchProductionArea>
        <FishingGear />
        <DaysOfCatch>2026-05-13</DaysOfCatch>
        <Weight>10200</Weight>
        <NumberOfPieces>0</NumberOfPieces>
        <Size />
        <Freshness>A</Freshness>
        <Processing>WHL</Processing>
        <BelowMinimumSize>false</BelowMinimumSize>
        <CatchCertificate />
      </Lot>
    </Lots>
    <OriginLots />
  </Traceability>
</Traceabilities>
```

---

## Notes

- Tokens expire after 4 hours. Call Token again to refresh `BearerToken`.
