### XML Example : 용어 설명
```xml
<?xml version="1.0" encoding="UTF-8"?>  <!-- prolog=version, encoding -->
<?xml:stylesheet type="text/xsl" href="ex3-1.xsl"?> 
<!-- Bus Interface -->             <!-- comment -->
<busInterface>                     <!-- super element -->
    <name>AXI</name>               <!-- sub/child element -->
    <ports>
        <port name='o_valid'>       <!-- tag attribute=attribute_value -->
            <msb>0</msb>            <!-- contents -->
            <lsb>0</lsb>
            <direction>out</direction>
        </port>
        <port name='i_ready'>
            <msb>0</msb>
            <lsb>0</lsb>
            <direction>in</direction>
        </port>
        <port name='o_addr'>
            <msb>31</msb>
            <lsb>0</lsb>
            <direction>out</direction>
        </port>
    </ports>
</busInterface>
```

### XML 제어용 Python Code
```python
import xml.etree.ElementTree as ET
tree = ET.parse('data.xml')
root = tree.getroot()

root.tag   # busInterface
root.attrb # {}

prinfor i in root:
   print (i.tag, i.attrib)
   print (i.attrib)
#>>> name {}
#>>> ports {}

root[0].txt   # AXI
root[1][0][2] # out (ports->port name='o_valid'->direction)

# sub tree에서 element 찾기
for port in root.iter('port'):
    print (port.attrib)
#>>> {'name': 'o_valid'}
#>>> {'name': 'i_ready'}
#>>> {'name': 'o_addr'}

# 현재 sub tree 에서 (root[1]) element 내에서 착
for port in root[1].findall('port'):
    name = port.get('name')
    direction = port.find('direction').text
    print (name, direction)
```

```python
    nsmap = {'1.4'  : ('spirit' , 'http://www.spiritconsortium.org/XMLSchema/SPIRIT/1.4'),
             '1.5'  : ('spirit' , 'http://www.spiritconsortium.org/XMLSchema/SPIRIT/1.5'),
             '2009' : ('spirit' , 'http://www.spiritconsortium.org/XMLSchema/SPIRIT/1685-2009'),
             '2014' : ('ipxact' , 'http://www.accellera.org/XMLSchema/IPXACT/1685-2014'),
    }
    nsversion = '1.5'
    ET.register_namespace(self.nsmap[self.nsversion][0], self.nsmap[self.nsversion][1])
    # register_namespace(prefix, uri)
    # -  name space의 prefix 등록. prefix는 namespace의 prefix입니다. uri는 이름 공간 URI입니다.
    #    이 name spze의 tag와 attribute는 가능하다면 주어진 접두사로 직렬화됩니다.
```

### XSL Format
```xml
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform" version="1.0>
    <xsl:template match="pattern">
    </xsl:template>
</xsl:stylesheet>

```
<xsl:stylesheet> Element는 XSL 문서의 root element를 나타냄

xmlns:xsl attribute는 'xsl'이라는 prefix 뒤에 있는 stylesheet 또는 template 의

name space 정의가 URL에 저장되어 있음

### IP-XACT Format
IP-XACT is an XML format that defines and describes individual, re-usable electronic circuit designs
to facilitate their use in creating integrated circuits.
IP-XACT was created by the SPIRIT Consortium as a standard to enable automated configuration and integration through tools.

spirit:-- 는 spirit name space를 따른다.

arm:-- 는 arm name space를 따른다. misc에 정의되어 있음

```xml
<?xml version="1.0" encoding="UTF-8"?>
<spirit:component xmlns:arm="http://www.arm.com/SPIRIT-arm" xmlns:spirit="http://www.spiritconsortium.org/XMLSchema/SPIRIT/1.5">
<spirit:vendor>opencores</spirit:vendor>
<spirit:library>ip</spirit:library>
<spirit:name>autointercon</spirit:name>
<spirit:version>0</spirit:version>
    <spirit:busInterfaces>
    </spirit:busInterfaces>
    <spirit:vendorExtensions>
        <arm:presence spirit:format="bool" spirit:resolve="immediate">true</arm:presence>
    </spirit:vendorExtensions>
</spirit:component>
```

참고:
https://docs.python.org/ko/3/library/xml.etree.elementtree.html
https://wikidocs.net/21140
