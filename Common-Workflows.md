# Common Workflows

Real-world examples and use cases for PowerNetbox.

## Bulk Import from CSV

### Import Devices

```powershell
# devices.csv:
# Name,DeviceType,Site,Status
# server01,1,1,active
# server02,1,1,active

Import-Csv devices.csv | ForEach-Object {
    New-NBDCIMDevice -Name $_.Name -Device_Type $_.DeviceType -Site $_.Site -Status $_.Status
}
```

### Import IP Addresses

```powershell
# ips.csv:
# Address,Description,Tenant
# 10.0.0.1/24,Web Server,1
# 10.0.0.2/24,Database Server,1

Import-Csv ips.csv | ForEach-Object {
    New-NBIPAMAddress -Address $_.Address -Description $_.Description -Tenant $_.Tenant
}
```

## Create VM with Interface and IP

```powershell
# Create VM
$vm = New-NBVirtualMachine -Name 'web-server-01' -Cluster 1 -Status 'active'

# Add interface
$interface = New-NBVirtualMachineInterface -Name 'eth0' -Virtual_Machine $vm.id

# Create IP address
$ip = New-NBIPAMAddress -Address '192.168.1.100/24'

# Assign IP to interface
Set-NBIPAMAddress -Id $ip.id `
    -Assigned_Object_Type 'virtualization.vminterface' `
    -Assigned_Object_Id $interface.id
```

## Inventory Report

### Export All Devices to CSV

```powershell
Get-NBDCIMDevice |
    Select-Object name, device_type, site, status, primary_ip4 |
    Export-Csv -Path 'device-inventory.csv' -NoTypeInformation
```

### Count Devices by Site

```powershell
Get-NBDCIMDevice |
    Group-Object -Property { $_.site.name } |
    Select-Object Name, Count |
    Sort-Object Count -Descending
```

### Find Devices Without IP

```powershell
Get-NBDCIMDevice | Where-Object { -not $_.primary_ip4 }
```

## IP Address Management

### Find Available IPs in Prefix

```powershell
# Get available IPs from a prefix
Get-NBIPAMPrefix -Prefix '10.0.0.0/24' | ForEach-Object {
    # Request next available IP
    $nextIP = Invoke-RestMethod -Uri "$($_.url)available-ips/" -Method POST
    $nextIP
}
```

### Find Duplicate IPs

```powershell
Get-NBIPAMAddress |
    Group-Object address |
    Where-Object { $_.Count -gt 1 } |
    Select-Object Name, Count
```

## Pipeline Operations

### Update Multiple Devices

```powershell
# Set all devices in site 1 to active
Get-NBDCIMDevice -Site 1 | Set-NBDCIMDevice -Status 'active'

# Add tag to all servers
Get-NBDCIMDevice -Name 'server*' | ForEach-Object {
    Set-NBDCIMDevice -Id $_.id -Tags @(1, 2)  # Tag IDs
}
```

### Bulk Delete (with confirmation)

```powershell
# Remove all planned devices
Get-NBDCIMDevice -Status 'planned' | Remove-NBDCIMDevice -Confirm
```

## Reporting

### Generate Site Summary

```powershell
$sites = Get-NBDCIMSite

foreach ($site in $sites) {
    $deviceCount = (Get-NBDCIMDevice -Site $site.id).Count
    $rackCount = (Get-NBDCIMRack -Site $site.id).Count

    [PSCustomObject]@{
        Site = $site.name
        Devices = $deviceCount
        Racks = $rackCount
    }
}
```

### VLAN Usage Report

```powershell
Get-NBIPAMVlan | Select-Object vid, name, site, tenant, status |
    Sort-Object vid |
    Format-Table -AutoSize
```

## Error Handling

```powershell
try {
    $device = New-NBDCIMDevice -Name 'server01' -Device_Type 1 -Site 1
    Write-Host "Created device: $($device.name)" -ForegroundColor Green
}
catch {
    Write-Host "Failed to create device: $($_.Exception.Message)" -ForegroundColor Red
}
```

## Scripting Best Practices

### Use Splatting for Readability

```powershell
$params = @{
    Name = 'new-server'
    Device_Type = 1
    Site = 1
    Status = 'active'
    Description = 'Provisioned via PowerNetbox'
}

New-NBDCIMDevice @params
```

### Store Connection for Scripts

```powershell
# At script start
$token = Get-Content 'token.txt'  # Or use SecretManagement module
$cred = [PSCredential]::new('api', (ConvertTo-SecureString $token -AsPlainText -Force))
Connect-NBAPI -Hostname 'netbox.example.com' -Credential $cred
```
