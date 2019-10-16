#!/bin/bash

az appservice plan create \
  -g webapps-dev-rg \
  -n gm-asp-dev-02 \
  --is-linux \
  --number-of-workers 1 \
  --sku S1

az webapp create \
  -g webapps-dev-rg \
  -p gm-asp-dev-02 \
  --runtime "node|6.2" \
  -n gm-webapp-dev-02