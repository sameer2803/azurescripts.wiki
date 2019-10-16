New-AzResourceGroup -Name webapps-prod-rg

New-AzAppServicePlan -ResourceGroupName webapps-prod-rg `
  -Name 'gm-asp-prod-01' `
  -Location westus `
  -Tier s1 `
  -NumberofWorkers 1

New-AzWebApp -ResourceGroupName webapps-prod-rg `
  -Name 'gm-webapp-prod-01' `
  -Location westus `
  -AppServicePlan gm-asp-prod-01