# MQTT-lab

Installera Mosquitto från [Eclipse](https://mosquitto.org/download/ "Mosquitto download")

Kör därefter följande kommandon från en terminal.

Förslag på **mosquitto** kommandon

## Publisher

```mosquitto_pub -h test.mosquitto.org -t mdu/ite130 -m "Detta är ett message"```

## Subscriber

```mosquitto_sub -h test.mosquitto.org -t mdu/ite130```

## Problem med att hitta kommandot

1. Om kommandot inte nås (can't find...) så saknas PATH (windows). Gå då till ```cd "c:\program files\mosquitto"``` och kör programmet därifrån.
2. Om programmet körs från bash kan man behöva starta med ```./mosquitto....```. Observera ./ före kommandot.
