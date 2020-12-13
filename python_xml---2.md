### XML 줄바꿈, 띄어쓰기 함수

```python
#-= example)
#-=   indent(root)
#-=   dump(root)

def indent(elem, level=0): #자료 출처 https://goo.gl/J8VoDK
    i = "\n" + level*"  "
    if len(elem):
        if not elem.text or not elem.text.strip():
            elem.text = i + "  "
        if not elem.tail or not elem.tail.strip():
            elem.tail = i
        for elem in elem:
            indent(elem, level+1)
        if not elem.tail or not elem.tail.strip():
            elem.tail = i
    else:
        if level and (not elem.tail or not elem.tail.strip()):
            elem.tail = i
```

### ElementTree 사용 방법
```python
import xml.etree.ElementTree as ET
# parse xml file
doc = ET.parse('data.xml')
# get root node
root = doc.getroot()
# root 하위에 country와 일치하는 첫번째 태그를 찾아서 return 한다. 없으면 None return
country_tag = root.find('country')
# root 하위에 country와 일치하는 모든 태그를 찾아서 list 형태로 return 한다.
country_tags = root.findall('country')
# root 하위에 country와 일치하는 첫번째 태그를 찾아서 해당 태그의 return 한다. 없으면 None return
country_text = root.findtext("country")

# root 이하 모든 child의 tag 명 출력, 중복 출력된다.
for child in root.iter():
    print (child.tag)
#>>> data
#>>> country
#>>> rank
#>>> year
#>>> ...
#>>> neighbor

# root 아래의 country에 대한 tag 출력
for country in root.iter('country'):
    print (country.tag)
#>>> country
#>>> country
#>>> country

for country in root.iter('country'):
    print ("="*20)
    print ('Country : ', country.attrib['name'])   # attribute 에 대해 dict로 받는다.
    print ('Rank    : ', country.findtext('rank')) # rank의 contents 값을 출력한다.
    print ('Year    : ', country.find('year').text) # year의 contents 값을 출력한다.
    for n in country.iter('neighbor'):
        print ('N : ', n.attrib)    # neighbor 의 attribute의 dict를 출력한다.

#>>> ====================
#>>> Country :  Liechtenstein
#>>> Rank    :  1
#>>> Year    :  2008
#>>> N :  {'name': 'Austria', 'direction': 'E'}
#>>> N :  {'name': 'Switzerland', 'direction': 'W'}
#>>> ====================
#>>> Country :  Singapore
#>>> Rank    :  4
#>>> Year    :  2011
#>>> N :  {'name': 'Malaysia', 'direction': 'N'}
#>>> ====================
#>>> Country :  Panama
#>>> Rank    :  68
#>>> Year    :  2011
#>>> N :  {'name': 'Costa Rica', 'direction': 'W'}
#>>> N :  {'name': 'Colombia', 'direction': 'E'}
```
### namespace 다루기
```python
_tag = 'component'
namespace = 'http://www.accellera.org/XMLSchema/IPXACT/1685-2014'
# 파싱할 때는 {namespace} prefix를 반드시 tag 앞에 붙여 줘야 한다.
#  ==> {http://www.accellera.org/XMLSchema/IPXACT/1685-2014}component <== why???
namespace_prefix = '{'+namespace+'}'
# XML 파일들 parsing 전에 ElementTree에 반드시 namespace 등록이 되어 있어야 한다.
ET.register_namespace('ipxact', namespace)

#doc = ET.parse('data.xml')
#root = doc.getroot()
#for child in elem.iter(namespace_prefix + 'country'):
#    print (child)

#namespace를 아래와 같이 Element앞에 prefix를 붙이면 아래 ports같이 namespace가 적용된다.
# --> namespace_prefix = {http://www.accellera.org/XMLSchema/IPXACT/1685-2014}
root = ET.Element(namespace_prefix+'ports')
# Element, attribute 추가하는 방법 - 1
node0_0 = ET.Element('port', name='i_clk')
node0_1 = ET.Element('dir')
node0_1.text = 'in'
node0_0.append(node0_1)

# Element, attribute 추가하는 방법 - 2
node1 = ET.Element('port')
node1.attrib['name'] = 'o_valid'
ET.SubElement(node1, 'dir').text = 'out'

root.append(node0_0)
root.append(node1)

indent(root)   # XML 줄바꿈, 띄어쓰기
ET.dump(root)

#>>> <ipxact:ports xmlns:ipxact="http://www.accellera.org/XMLSchema/IPXACT/1685-2014">
#>>>   <port name="i_clk">
#>>>     <dir>in</dir>
#>>>   </port>
#>>>   <port name="o_valid">
#>>>     <dir>out</dir>
#>>>   </port>
#>>> </ipxact:ports>

```