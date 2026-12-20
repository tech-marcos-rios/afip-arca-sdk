# Afip.Arca.Sdk — Contexto para Claude Code

Librería .NET multi-target (`net8.0` + `netstandard2.0`) publicada en [NuGet.org](https://www.nuget.org/packages/Afip.Arca.Sdk) para integración con los Web Services oficiales de **AFIP/ARCA** (Argentina).

> Los lineamientos obligatorios de arquitectura, código y commits están en [`.claude/CLAUDE.md`](.claude/CLAUDE.md) y el detalle técnico en [`docs/04-architecture.md`](docs/04-architecture.md).

## Stack

- `net8.0` + `netstandard2.0`, C# 12
- `Microsoft.Extensions.*` (DI, Options, Logging, Http) + `Microsoft.Extensions.Http.Polly` + `System.Security.Cryptography.Pkcs`
- SOAP/XML construido manualmente con `XDocument` (sin code-gen WSDL)
- xUnit + FluentAssertions + NSubstitute (28 tests unitarios)

## Arquitectura (`src/Afip.Arca.Sdk/`)

```text
src/Afip.Arca.Sdk/
├── AfipClient.cs / IAfipClient.cs   ← Facade público
├── Configuration/                   ← AfipOptions, AfipEnvironment, AddAfipSdk(), AddAfipClientFactory<T>()
├── Authentication/                  ← WSAA (CMS/PKCS#7 o provider externo) + IAccessTicketCache
├── Invoicing/                       ← WSFEv1 (InvoiceBuilder, InvoiceValidator, InvoiceService)
├── IncomeTax/                       ← Ganancias RG 830 (Calculation) + SIRE (Reporting)
├── MultiTenancy/                    ← DynamicAfipClientFactory (contenedores DI aislados por CUIT)
└── Common/                          ← Exceptions tipadas, IClock, HttpSoapInvoker
```

## Ambientes AFIP

| Ambiente | WSAA | WSFEv1 |
|---|---|---|
| Homologación | `wsaahomo.afip.gov.ar` | `wswhomo.afip.gov.ar` |
| Producción | `wsaa.afip.gov.ar` | `servicios1.afip.gov.ar` |

Se controla con `AfipOptions.Environment` (`AfipEnvironment.Homologation` / `AfipEnvironment.Production`). **Nunca** cambiar a producción sin aprobación explícita.

## Reglas clave

- Los certificados (`.pfx` / `.p12` / `.key`) reales NUNCA se commitean.
- Identificadores, XMLDoc (`<summary>`) y mensajes de excepción van en **inglés**; documentación funcional en **español** (ver `.claude/CLAUDE.md`).
- Confirmar antes de incrementar `<VersionPrefix>` en `Directory.Build.props`.

## Comandos útiles

```bash
dotnet build Afip.Arca.Sdk.sln -c Release
dotnet test Afip.Arca.Sdk.sln -c Release
dotnet pack src/Afip.Arca.Sdk/Afip.Arca.Sdk.csproj -c Release -o ./artifacts
```

## Estado actual

- [x] WSAA — autenticación con firma CMS/PKCS#7 o provider externo + caché de TA con invalidación automática
- [x] WSFEv1 — `FEDummy`, `FECompUltimoAutorizado`, `FECAESolicitar` (validado end-to-end contra homologación con CAE real)
- [x] Ganancias RG 830 (cálculo offline) + cliente SIRE (pendiente validación contra AFIP real)
- [x] Multi-tenancy con contenedores DI aislados por CUIT (`AddAfipClientFactory<TProvider>()`)
- [x] Publicado en NuGet.org — `v1.0.0` vía GitHub Actions con Trusted Publishing (OIDC)
- [ ] Validar SIRE contra AFIP real
- [ ] `FECompConsultar` y `FEParamGet*` (con caché)
- [ ] Caché distribuido opcional (`IAccessTicketCache` sobre Redis)
- [ ] WSFEXv1 — facturación de exportaciones
