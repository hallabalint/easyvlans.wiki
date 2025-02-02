**Configuration file markdown**
# Specify xml version (optional)
In the first line, you can specify the xml version, like: `<?xml version="1.0" encoding="utf-8"?>`

You must to follow the standard XML rules, the parser not correct the wrong syntax. 
# Configuration
## Root tag
You need to write the configuration between `<easyvlnas>` and `</easyvlans>` tag
## One instance
You may have to allow only one running instance of the program with the `<one_instance>` tag.
You can specify in the root tag. You can specify the instace with `id` attribute, and you can set the program to hide on startup with the `start_visible` attribute.

E.g `<one_instance id="network1" start_visible="true"/>`

## Remote >> snmp

The program has other, built in interfaces to control switches from one place. You can sepcify this interfaces between `<remotes>` and `</remotes>` 

Now the only avaiable remote is the [[Snmp Agent]]. You can enable it with `<snmp />` tag.

The tag's attribute:
- port
- community_read
- community_write

E.g:
`<remotes><snmp port="161" community_read="public" community_write="private"/></remotes>`
## Vlans
You can specify the avaiable Vlans between `<vlans>` and `</vlans>` tags.
### Vlan
To do this, you need to add `<vlan>` tags. The tags has 2 attribute, `id` and `name`.

### Vlanset
You can crate a group of vlans, called valnset. To create one, you need to create `<vlanset>` tag in the `<vlans>`. The vlanset has `id`, and  `vlans` attribute. At the `vlans` attribute you can add vlans, separated by `,` (coma)

We will descirbe vlanset usage below in this documentation.

Eg: `<vlans><vlan id="17" name="Events"/><vlan id="85" name="System"/><vlan id="9" name="MGMNT"/><vlanset id="color" vlans="85,9"/></vlans>`

## Switches