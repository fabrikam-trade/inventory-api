# inventory-api

Stock levels and reservations across distributor warehouses. Part of Fabrikam Trade.

## New service checklist

- [x] Repo created from service-template
- [x] Dockerfile + CI
- [x] Contoso Platform SDK wired in
- [ ] Alerting
- [ ] Runbook
- [ ] Load test
- [ ] Ownership entry in the service catalog

## Build

    docker build -f src/Fabrikam.Inventory.Api/Dockerfile -t fabrikam-inventory-api .

---

*Fabrikam is a fictional company. This repository is part of a deliberately
vulnerable, synthetic demo environment built for the
[Burndown Security](https://www.youtube.com/@burndownsecurity) YouTube channel.
Nothing here is production software — do not deploy it.*
