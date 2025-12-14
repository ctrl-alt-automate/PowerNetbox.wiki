# DCIM Examples

Examples for Data Center Infrastructure Management (DCIM) operations.

## Sites

### List All Sites

```powershell
Get-NBDCIMSite
```

### Create a Site

```powershell
New-NBDCIMSite -Name 'Amsterdam DC' -Slug 'amsterdam-dc' -Status 'active'
```

### Update a Site

```powershell
Set-NBDCIMSite -Id 1 -Description 'Primary datacenter in Amsterdam'
```

## Devices

### List All Devices

```powershell
Get-NBDCIMDevice
```

### Get Device by Name

```powershell
Get-NBDCIMDevice -Name 'server01'
```

### Get Devices by Site

```powershell
Get-NBDCIMDevice -Site 1
```

### Get Active Devices

```powershell
Get-NBDCIMDevice -Status 'active'
```

### Create a Device

```powershell
$params = @{
    Name        = 'server01'
    Device_Type = 1      # Device type ID
    Site        = 1      # Site ID
    Role        = 1      # Device role ID
    Status      = 'active'
}
New-NBDCIMDevice @params
```

### Update Device Status

```powershell
Set-NBDCIMDevice -Id 1 -Status 'offline'
```

### Delete a Device

```powershell
Remove-NBDCIMDevice -Id 1 -Confirm
```

## Interfaces

### Get Device Interfaces

```powershell
Get-NBDCIMInterface -Device_Id 1
```

### Create an Interface

```powershell
New-NBDCIMInterface -Name 'eth0' -Device 1 -Type '1000base-t'
```

### Update Interface

```powershell
Set-NBDCIMInterface -Id 1 -Enabled $true -Description 'Management interface'
```

## Racks

### List Racks in a Site

```powershell
Get-NBDCIMRack -Site 1
```

### Create a Rack

```powershell
New-NBDCIMRack -Name 'Rack-A01' -Site 1 -U_Height 42 -Status 'active'
```

### Get Rack with Devices

```powershell
$rack = Get-NBDCIMRack -Id 1
Get-NBDCIMDevice -Rack $rack.id
```

## Cables

### List All Cables

```powershell
Get-NBDCIMCable
```

### Create a Cable

```powershell
$params = @{
    A_Terminations = @(@{object_type = 'dcim.interface'; object_id = 1})
    B_Terminations = @(@{object_type = 'dcim.interface'; object_id = 2})
    Type           = 'cat6'
    Status         = 'connected'
}
New-NBDCIMCable @params
```

## Locations & Regions

### Create a Region

```powershell
New-NBDCIMRegion -Name 'Europe' -Slug 'europe'
```

### Create a Location

```powershell
New-NBDCIMLocation -Name 'Floor 1' -Slug 'floor-1' -Site 1
```

## Manufacturers & Device Types

### List Manufacturers

```powershell
Get-NBDCIMManufacturer
```

### Create a Manufacturer

```powershell
New-NBDCIMManufacturer -Name 'Dell' -Slug 'dell'
```

### List Device Types

```powershell
Get-NBDCIMDeviceType
```

### Get Device Types by Manufacturer

```powershell
Get-NBDCIMDeviceType -Manufacturer 1
```

## Platforms

### List Platforms

```powershell
Get-NBDCIMPlatform
```

### Create a Platform

```powershell
New-NBDCIMPlatform -Name 'Ubuntu 22.04' -Slug 'ubuntu-22-04'
```

## Bulk Operations

### Export All Devices to CSV

```powershell
Get-NBDCIMDevice |
    Select-Object name, @{N='site';E={$_.site.name}}, status, serial |
    Export-Csv -Path 'devices.csv' -NoTypeInformation
```

### Update Multiple Devices

```powershell
# Set all devices in site to maintenance
Get-NBDCIMDevice -Site 1 | ForEach-Object {
    Set-NBDCIMDevice -Id $_.id -Status 'planned'
}
```

### Count Devices per Site

```powershell
Get-NBDCIMDevice |
    Group-Object { $_.site.name } |
    Select-Object Name, Count |
    Sort-Object Count -Descending
```
