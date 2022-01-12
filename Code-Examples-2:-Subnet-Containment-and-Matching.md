* [Check if Subnet Contains Address or Subnet](#check-if-subnet-contains-address-or-subnet)
* [Check if Address or Subnet Falls within Arbitrary Address Range](#check-if-address-or-subnet-falls-within-arbitrary-address-range)


&#8203;
## Check if Subnet contains Address or Subnet
Containment and equality checks work the same regardless of whether something is a subnet or address.  Generally, you can use the `Contains` method in any of the Address types for containment checks:  
```go
var containing bool = ipaddr.NewIPAddressString("1::3-4:5-6").GetAddress().
	Contains(ipaddr.NewIPAddressString("1::4:5").GetAddress()) //true
```
But there are other options and other considerations.

### *Containment within a CIDR prefix block*

The most typical scenario is checking for containment within a CIDR prefix block like 10.10.20.0/30.  The address 10.10.20.0/30 is parsed as a CIDR prefix block subnet because [the host, the last two bits, are zero](https://github.com/seancfoley/ipaddress-go/wiki/Code-Examples-1:-Creating,-Parsing,-Checking-Host-Address-Subnet,-Extracting-Address-Subnet-Info#parse-ip-address-string-with-prefix-length-as-subnet-or-ip-address).  Because such addresses are parsed directly to CIDR block subnets, `IPAddressString` can be used to immediately check for containment, which is a bit quicker and avoids `IPAddress` instance creation.
```java
contains("10.10.20.0/30", "10.10.20.3")
contains("10.10.20.0/30", "10.10.20.5")
contains("10.10.20.0/30", "10.10.20.0/31")
contains("1::/64", "1::1")
contains("1::/64", "2::1")
contains("1::/64", "1::/32")
contains("1::/64", "1::/112")
contains("1::3-4:5-6", "1::4:5")
contains("1-2::/64", "2::")
contains("bla", "foo")

func contains(network, address string) {
	one, two := ipaddr.NewIPAddressString(network), ipaddr.NewIPAddressString(address)
	fmt.Printf("%v contains %v %v\n", one, two, one.Contains(two))
}
```
Output:

    10.10.20.0/30 contains 10.10.20.3 true
    10.10.20.0/30 contains 10.10.20.5 false
    10.10.20.0/30 contains 10.10.20.0/31 true
    1::/64 contains 1::1 true
    1::/64 contains 2::1 false
    1::/64 contains 1::/32 false
    1::/64 contains 1::/112 true
    1::3-4:5-6 contains 1::4:5 true
    1-2::/64 contains 2:: true
    bla contains foo false
  
### *Containment within the enclosing CIDR prefix block*

Suppose you had the address 10.10.20.1/30 instead.  This is not parsed as a subnet, [because the host, the last two bits, are not zero](https://github.com/seancfoley/ipaddress-go/wiki/Code-Examples-1:-Creating,-Parsing,-Checking-Host-Address-Subnet,-Extracting-Address-Subnet-Info#parse-ip-address-string-with-prefix-length-as-subnet-or-ip-address).  This is parsed as the individual address 10.10.20.1.

If you wish to check the associated prefix block (the block of addresses sharing the same prefix) for containment of another subnet or address, you must get the associated prefix block, and then check that block for containment.  Use [`toPrefixBlock()` to convert any address or subnet to the associated prefix block subnet](https://github.com/seancfoley/ipaddress-go/wiki/Code-Examples-1:-Creating,-Parsing,-Checking-Host-Address-Subnet,-Extracting-Address-Subnet-Info#to-get-just-the-prefix-block-subnet) first.  Of course, this also works for subnets that are already CIDR prefix blocks.  If you want to get an exact look at the network and host bits, use `ToBinaryString()`.
```go
prefixedAddrStr, addrStr := "10.10.20.1/30", "10.10.20.3"
contains(prefixedAddrStr, addrStr)
enclosingBlockContains(prefixedAddrStr, addrStr)

prefixedAddrStr, addrStr = "1::f/64", "1::1"
contains(prefixedAddrStr, addrStr)
enclosingBlockContains(prefixedAddrStr, addrStr)

func enclosingBlockContains(network, address string) {
	one, two := ipaddr.NewIPAddressString(network), ipaddr.NewIPAddressString(address)
	oneAddr := one.GetAddress().ToPrefixBlock()
	twoAddr := two.GetAddress()
	fmt.Printf("%v block %v contains %v %v\n", one, oneAddr, twoAddr, oneAddr.Contains(twoAddr))
}
```
Output:
```
10.10.20.1/30 contains 10.10.20.3 false
10.10.20.1/30 block 10.10.20.0/30 contains 10.10.20.3 true
1::f/64 contains 1::1 false
1::f/64 block 1::/64 contains 1::1 true
```

### *Comparing just the prefix*

Alternatively, you can simply check just the CIDR prefixes for containment using `prefixContains` or equality using `prefixEquals` of `IPAddressString`.  The latter is what many libraries do in all cases, since those other libraries do not support the additional formats supported by this library.  These two options ignore the CIDR host entirely.
```go
prefixedAddrStr, addrStr := "10.10.20.1/30", "10.10.20.3"
contains(prefixedAddrStr, addrStr)
prefixContains(prefixedAddrStr, addrStr)

prefixedAddrStr, addrStr = "1::f/64", "1::1"
contains(prefixedAddrStr, addrStr)
prefixContains(prefixedAddrStr, addrStr)

func prefixContains(network, address string) {
	one, two := ipaddr.NewIPAddressString(network), ipaddr.NewIPAddressString(address)
	fmt.Printf("%v prefix contains %v %v\n", one, two, one.PrefixContains(two))
}
```
Output:
```
10.10.20.1/30 contains 10.10.20.3 false
10.10.20.1/30 prefix contains 10.10.20.3 true
1::f/64 contains 1::1 false
1::f/64 prefix contains 1::1 true
```

&#8203;
## Check if Address or Subnet Falls within Arbitrary Address Range
```go
func rng(lowerStr, upperStr, str string) {
	lower := ipaddr.NewIPAddressString(lowerStr).GetAddress()
	upper := ipaddr.NewIPAddressString(upperStr).GetAddress()
	addr := ipaddr.NewIPAddressString(str).GetAddress()
	rng := lower.SpanWithRange(upper)
	fmt.Printf("%v contains %v %v\n", rng, addr, rng.Contains(addr))
}

rng("192.200.0.0", "192.255.0.0", "192.200.3.0")
rng("2001:0db8:85a3::8a2e:0370:7334", "2001:0db8:85a3::8a00:ff:ffff",
	"2001:0db8:85a3::8a03:a:b")
rng("192.200.0.0", "192.255.0.0", "191.200.3.0")
rng("2001:0db8:85a3::8a2e:0370:7334", "2001:0db8:85a3::8a00:ff:ffff",
	"2002:0db8:85a3::8a03:a:b")
```
Output:

    192.200.0.0 -> 192.255.0.0 contains 192.200.3.0 true
    2001:db8:85a3::8a00:ff:ffff -> 2001:db8:85a3::8a2e:370:7334 contains 2001:db8:85a3::8a03:a:b true
    192.200.0.0 -> 192.255.0.0 contains 191.200.3.0 false
    2001:db8:85a3::8a00:ff:ffff -> 2001:db8:85a3::8a2e:370:7334 contains 2002:db8:85a3::8a03:a:b false
