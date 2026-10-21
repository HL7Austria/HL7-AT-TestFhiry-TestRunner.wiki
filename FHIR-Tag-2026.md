# Setup for the TestRunner

The overall setup is as follows:
1. Clone the repository
2. Prepare the environment
3. Adapt the `config.json` template 
4. Use the [AT-FHIR-Core-R5 - STU3](https://build.fhir.org/ig/HL7Austria/HL7-AT-FHIR-Core-R5/en/) Implementation Guide
5. Set up a local HAPI FHIR JPA Starter R5 Server using Docker
6. Execute the tests

## Cloning the Repository

`git clone https://github.com/HL7Austria/HL7-AT-TestFhiry-TestRunner.git`

## Prepare the Environment

1. Install a Python $\geq$ 3.12
2. Optional: Create a [Virtual Environment](https://docs.python.org/3/library/venv.html) using `python -m venv .venv
3. Run `pip install -r requirements.txt`

## Adapt The `config.json` Template

```json
{
  "url": "https://build.fhir.org/ig/HL7Austria/HL7-AT-FHIR-Core-R5/en/",
  "path": "<path/to/the/cloned/repo>/data",
  "testscripts": [
    "Test_Scripts/TestScript-testscript-patient-create-at-core.json",
    "Test_Scripts/TestScript-testscript-patient-update-at-core.json"
  ],
  "fhirServer" : "http://localhost:8080/fhir",
  "validation" : {
    "fhirVersion" : "5.0"
  },
  "logging": {
    "consoleLevel": "INFO",
    "fileLevel": "DEBUG",
    "communicationLogs": true,
    "includeCommunicationInLog": false
  }
}

```

## Downloading the Implementation Guide and Resources

Run `python /impl/ig_loader/load_ig_from_internet.py --config impl/config.json`

## Setup HAPI FHIR JPA Starter

Create a `docker-compose.yml` file with the following contents:
```yml
  hapi-fhir:
    image: hapiproject/hapi:latest
    container_name: hapi-fhir
    ports:
      - "8080:8080"
    environment:
      # In-memory H2 database - all data is lost when the container stops
      - spring.datasource.url=jdbc:h2:mem:hapi;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE
      - spring.datasource.driverClassName=org.h2.Driver
      - spring.datasource.username=sa
      - spring.datasource.password=
      - spring.jpa.properties.hibernate.dialect=ca.uhn.fhir.jpa.model.dialect.HapiFhirH2Dialect
      - hapi.fhir.fhir_version=R5
      - hapi.fhir.allow_multiple_delete=true
      - hapi.fhir.allow_external_references=true
      # Fixtures reference resources that are not pre-loaded on the server
      # (e.g. Patient.managingOrganization), so do not reject them on write
      - hapi.fhir.enforce_referential_integrity_on_write=false
```
And start the docker container.

## Execute the Tests

Run TestRunner with `python -m impl --config impl/config.json`
