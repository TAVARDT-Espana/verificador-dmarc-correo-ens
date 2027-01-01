<p align="center">
  <a href="https://ag.tavardt.com/es/">
    <img src="https://ag.tavardt.com/assets/img/tavardt-banner.png" alt="TAVARDT" width="1024" />
  </a>
</p>

# Auditor DMARC, SPF & DKIM (ENS & CCN-CERT)

[![CI](https://github.com/TAVARDT-Espana/verificador-dmarc-correo-ens/actions/workflows/ci.yml/badge.svg)](https://github.com/TAVARDT-Espana/verificador-dmarc-correo-ens/actions/workflows/ci.yml)
[![TAVARDT Diagnóstico Web](https://img.shields.io/badge/TAVARDT-Diagn%C3%B3stico%20Web-1e00ff.svg)](https://tools.tavardt.com/es/verificador-dmarc-correo/)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Esquema Nacional de Seguridad (ENS) y guías CCN-CERT para autenticación de correo electrónico (DMARC, SPF, DKIM) en España.

***

## 1. Alcance Técnico y Anti-Suplantación

Audita `v=DMARC1` (`p=reject`/`quarantine`/`rua`), `v=spf1` (`-all`) y clave pública `DKIM` vía DNS-over-HTTPS sin dependencias externas.

***

## 2. Uso Rápido (CLI Sin Dependencias)

```bash
python guardian.py su-dominio.es
python guardian.py su-dominio.es --selector google --markdown --strict
```

```text
============================================================================
  TAVARDT: Auditor DMARC, SPF & DKIM (ENS & CCN-CERT)
============================================================================
  Dominio: su-dominio.es
  Puntuación:  [####################] 100/100 (Nota A+)
  Estado: PROTEGIDO (>= 80)
============================================================================
```

***

## 3. Automatización en GitHub Actions (CI/CD)

```yaml
name: DMARC & SPF Audit
on: [push, pull_request]

jobs:
  email-auth:
    runs-on: ubuntu-latest
    steps:
      - uses: TAVARDT-Espana/verificador-dmarc-correo-ens@v1
        with:
          target: su-dominio.es
          selector: "google"
          strict: "true"
          format: "markdown"
```

***

## 4. Pruebas Automatizadas

```bash
python -m unittest discover -s tests -p "test_*.py" -v
```

***

## 5. Preguntas Frecuentes (FAQ Legal y Técnico)

### 1. ¿Cómo apoya este auditor al ENS y las guías del CCN-CERT?

El ENS y el CCN-CERT recomiendan DMARC (`p=reject`), SPF (`-all`) y DKIM para impedir la suplantación de identidad (spoofing/BEC).

### 2. ¿Por qué `p=none` obtiene menor puntuación que `p=reject`?

`p=none` solo monitoriza sin bloquear correos falsificados; `p=reject` impide su entrega.

### 3. ¿Requiere instalar `dnspython`?

No. Consulta registros TXT mediante DNS-over-HTTPS usando solo la biblioteca estándar de Python.

### 4. ¿Cómo comprobar selectores DKIM específicos?

Indique `--selector google`, `--selector selector1` o el selector de su proveedor.

### 5. ¿Cómo automatizar la revisión en GitHub Actions?

Configure `strict: "true"` para fallar el workflow si la puntuación es inferior a 80/100.

***

## Enlaces Útiles

* **Verificador Web Gratuito:** https://tools.tavardt.com/es/verificador-dmarc-correo/
* **Portal Corporativo:** https://ag.tavardt.com/es/
* **Contacto Técnico:** https://ag.tavardt.com/es/contacto/

***

## Licencia

Distribuido bajo la Licencia MIT. Consulte [LICENSE](LICENSE).

© 2027 TAVARDT. Todos los derechos reservados.
