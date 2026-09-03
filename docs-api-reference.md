# Library reference

Dealing with many SNMP features may quickly overwhelm developers who aim at a quick and trivial task, PySNMP employs a layered architecture approach where the topmost programming API tries to be as simple as possible to allow immediate solutions for most common use cases. It will let you perform SNMP GET/SET/WALK and TRAP/INFORM operations by pasting code snippets from PySNMP documentation and example scripts right into your Python interactive session.

Most of SNMP operations involve packet exchange over network. PySNMP is shipped with a set of bindings to popular asynchronous Python I/O frameworks that let you run PySNMP in parallel with other tasks your application may perform.

## Synchronous SNMP

Most simple and strightforward way to use PySNMP is by employing its Synchronous, blocking API. It's also the default API offered by users on *pysnmp.hlapi* sub-package import.

Command Generator

- `/docs/hlapi/asyncore/sync/manager/cmdgen/getcmd` *(not present in source)*
- `/docs/hlapi/asyncore/sync/manager/cmdgen/setcmd` *(not present in source)*
- `/docs/hlapi/asyncore/sync/manager/cmdgen/nextcmd` *(not present in source)*
- `/docs/hlapi/asyncore/sync/manager/cmdgen/bulkcmd` *(not present in source)*

Notification Originator

- `/docs/hlapi/asyncore/sync/agent/ntforg/notification` *(not present in source)*

### Transport configuration

The following shortcut classes convey configuration information to SNMP engine's Local Configuration Datastore ([RFC 2271](https://tools.ietf.org/html/rfc2271#section-3.4.2)) as well as to underlying socket API. Once committed to LCD, SNMP engine saves its configuration for the lifetime of SNMP engine object.

### pysnmp.hlapi.UdpTransportTarget

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.UdpTransportTarget)

### pysnmp.hlapi.Udp6TransportTarget

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.Udp6TransportTarget)

## Asynchronous: asyncore

The `asyncore` module is in Python standard library since ancient times. Main loop is built around `select` dispatcher, user code is invoked through callback callables.

Command Generator

- `/docs/hlapi/asyncore/manager/cmdgen/getcmd` *(not present in source)*
- `/docs/hlapi/asyncore/manager/cmdgen/setcmd` *(not present in source)*
- `/docs/hlapi/asyncore/manager/cmdgen/nextcmd` *(not present in source)*
- `/docs/hlapi/asyncore/manager/cmdgen/bulkcmd` *(not present in source)*

Notification Originator

- `/docs/hlapi/asyncore/agent/ntforg/notification` *(not present in source)*

### Transport configuration

### pysnmp.hlapi.asyncore.UdpTransportTarget

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.asyncore.UdpTransportTarget)

### pysnmp.hlapi.asyncore.Udp6TransportTarget

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.asyncore.Udp6TransportTarget)

## Asynchronous: asyncio

The `asyncio` module first appeared in standard library since Python 3.3 (in provisional basis). Its main design feature is that it makes asynchronous code looking like synchronous one. That greately simplifies development and maintanence.

Command Generator

- [[docs-hlapi-asyncio-manager-cmdgen-getcmd]]
- [[docs-hlapi-asyncio-manager-cmdgen-setcmd]]
- [[docs-hlapi-asyncio-manager-cmdgen-nextcmd]]
- [[docs-hlapi-asyncio-manager-cmdgen-bulkcmd]]

Notification Originator

- [[docs-hlapi-asyncio-agent-ntforg-notification]]

### Transport configuration

### pysnmp.hlapi.asyncio.UdpTransportTarget

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.asyncio.UdpTransportTarget)

### pysnmp.hlapi.asyncio.Udp6TransportTarget

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.asyncio.Udp6TransportTarget)

## SNMP Engine

SNMP Engine is a central, stateful object used by all SNMP v3 substsems. Calls to high-level Applications API also consume SNMP Engine object on input.

### pysnmp.hlapi.SnmpEngine(snmpEngineID=None)

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.SnmpEngine(snmpEngineID=None))

## Security Parameters

Calls to high-level Applications API consume Security Parameters configuration object on input. The shortcut classes described in this section convey configuration information to SNMP engine's Local Configuration Datastore ([RFC 2271](https://tools.ietf.org/html/rfc2271#section-3.4.2)). Once committed to LCD, SNMP engine saves its configuration for the lifetime of SNMP engine object.

### Community-based

Security Parameters object is Security Model specific. The `CommunityData` class is used for configuring Community-Based Security Model of SNMPv1/SNMPv2c.

### pysnmp.hlapi.CommunityData(communityIndex, communityName=None, mpModel=1, contextEngineId=None, contextName='', tag='')

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.CommunityData(communityIndex, communityName=None, mpModel=1, contextEngineId=None, contextName='', tag=''))

### User-based

The `UsmUserData` class provides SNMPv3 User-Based Security Model configuration for SNMP v3 systems.

### pysnmp.hlapi.UsmUserData(userName, authKey=None, privKey=None, authProtocol=usmNoAuthProtocol, privProtocol=usmNoPrivProtocol, securityEngineId=None, authKeyType=usmKeyTypePassphrase, privKeyType=usmKeyTypePassphrase)

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.UsmUserData(userName, authKey=None, privKey=None, authProtocol=usmNoAuthProtocol, privProtocol=usmNoPrivProtocol, securityEngineId=None, authKeyType=usmKeyTypePassphrase, privKeyType=usmKeyTypePassphrase))

**Authentication protocol identifiers**

### pysnmp.hlapi.usmNoAuthProtocol

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.usmNoAuthProtocol)

### pysnmp.hlapi.usmHMACMD5AuthProtocol

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.usmHMACMD5AuthProtocol)

### pysnmp.hlapi.usmHMACSHAAuthProtocol

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.usmHMACSHAAuthProtocol)

### pysnmp.hlapi.usmHMAC128SHA224AuthProtocol

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.usmHMAC128SHA224AuthProtocol)

### pysnmp.hlapi.usmHMAC192SHA256AuthProtocol

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.usmHMAC192SHA256AuthProtocol)

### pysnmp.hlapi.usmHMAC256SHA384AuthProtocol

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.usmHMAC256SHA384AuthProtocol)

### pysnmp.hlapi.usmHMAC384SHA512AuthProtocol

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.usmHMAC384SHA512AuthProtocol)

**Privacy (encryption) protocol identifiers**

### pysnmp.hlapi.usmNoPrivProtocol

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.usmNoPrivProtocol)

### pysnmp.hlapi.usmDESPrivProtocol

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.usmDESPrivProtocol)

### pysnmp.hlapi.usm3DESEDEPrivProtocol

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.usm3DESEDEPrivProtocol)

### pysnmp.hlapi.usmAesCfb128Protocol

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.usmAesCfb128Protocol)

### pysnmp.hlapi.usmAesCfb192Protocol

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.usmAesCfb192Protocol)

### pysnmp.hlapi.usmAesCfb256Protocol

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.usmAesCfb256Protocol)

### pysnmp.hlapi.usmAesBlumenthalCfb192Protocol

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.usmAesBlumenthalCfb192Protocol)

### pysnmp.hlapi.usmAesBlumenthalCfb256Protocol

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.usmAesBlumenthalCfb256Protocol)

**Key material types**

### pysnmp.hlapi.usmKeyTypePassphrase

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.usmKeyTypePassphrase)

### pysnmp.hlapi.usmKeyTypeMaster

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.usmKeyTypeMaster)

### pysnmp.hlapi.usmKeyTypeLocalized

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.usmKeyTypeLocalized)

> [!NOTE]
> SNMP authentication and encryption keys must be at least *8* and at most *32* octets long.

Transport configuration is I/O framework specific and is described in respective sections.

## SNMP Context

SNMP engine may serve several instances of the same MIB within possibly multiple SNMP entities. SNMP context is a tool for unambiguously identifying a collection of MIB variables behind the SNMP engine. See [RFC 3411](https://tools.ietf.org/html/rfc3411#section-3.3.1) for details.

> [!NOTE]
> The SNMP context information is not tied to SNMPv3/USM user, but it is transferred in SNMPv3 message header.
>
> Legacy SNMPv1/v2c protocols do not accommodate the SNMP context information at all.
>
> To fit legacy SNMPv1/SNMPv2c systems into unified SNMPv3 architecture, the mapping procedure is introduced by [RFC 2576](https://tools.ietf.org/html/rfc2576#section-5.1) which essentially lets you first configure and then supply the missing items (e.g. *contextName*, *contextEngineId* and other) to the upper layers of SNMP stack based on SNMPv1/v2c *communityName* and transport endpoint.
>
> The SNMP context information necessary for this mapping procedure to operate is supplied through the `CommunityData` object.

### pysnmp.hlapi.ContextData

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.hlapi.ContextData)

## MIB services

### MIB Variables

SNMP MIB variable is identified by an OBJECT IDENTIFIER (OID) and is accompanied by a value belonging to one of SNMP types ([RFC 1902](https://tools.ietf.org/html/rfc1902#section-2)). This pair is collectively called a variable-binding in SNMP parlance.

The `rfc1902` module implements [RFC 1902](https://tools.ietf.org/html/rfc1902#section-2) MACRO definiitons.

### pysnmp.smi.rfc1902.ObjectIdentity

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.smi.rfc1902.ObjectIdentity)

### pysnmp.smi.rfc1902.ObjectType

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.smi.rfc1902.ObjectType)

### MIB notification types

SNMP Notifications are enumerated and imply including certain set of MIB variables. Notification Originator applications refer to MIBs for MIB notifications through *NOTIFICATION-TYPE* ASN.1 macro. It conveys a set of MIB variables to be gathered and reported in SNMP Notification. The `rfc1902` module implements [RFC 1902](https://tools.ietf.org/html/rfc1902#section-2) macro definiitons.

### pysnmp.smi.rfc1902.NotificationType

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.smi.rfc1902.NotificationType)

## SNMP base types

SNMP represents real-world objects it serves along with their states in form of values. Those values each belong to one of SNMP types ([RFC 1902](https://tools.ietf.org/html/rfc1902#section-2)) which, in turn, are based on [ASN.1](https://en.wikipedia.org/wiki/Abstract_Syntax_Notation_One) data description language. PySNMP types are derived from [Python ASN.1 types](http://snmplabs.com/pyasn1/) implementation.

### Null type

### pysnmp.proto.rfc1902.Null(initializer)

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.proto.rfc1902.Null(initializer))

> [!NOTE]
> The `NULL` type actually belongs to the base ASN.1 types. It is not defined in [RFC 1902](https://tools.ietf.org/html/rfc1902#section-2) as an SNMP type. The `Null` type is exposed through `rfc1902` module just for convenience.

### Integer32 type

### pysnmp.proto.rfc1902.Integer32(initializer)

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.proto.rfc1902.Integer32(initializer))

### Integer type

### pysnmp.proto.rfc1902.Integer(initializer)

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.proto.rfc1902.Integer(initializer))

### OctetString type

### pysnmp.proto.rfc1902.OctetString(strValue=None, hexValue=None)

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.proto.rfc1902.OctetString(strValue=None, hexValue=None))

### IpAddress type

### pysnmp.proto.rfc1902.IpAddress(strValue=None, hexValue=None)

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.proto.rfc1902.IpAddress(strValue=None, hexValue=None))

### ObjectIdentifier type

### pysnmp.proto.rfc1902.ObjectIdentifier(initializer)

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.proto.rfc1902.ObjectIdentifier(initializer))

### Counter32 type

### pysnmp.proto.rfc1902.Counter32(initializer)

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.proto.rfc1902.Counter32(initializer))

### Gauge32 type

### pysnmp.proto.rfc1902.Gauge32(initializer)

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.proto.rfc1902.Gauge32(initializer))

### Unsigned32 type

### pysnmp.proto.rfc1902.Unsigned32(initializer)

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.proto.rfc1902.Unsigned32(initializer))

### TimeTicks type

### pysnmp.proto.rfc1902.TimeTicks(initializer)

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.proto.rfc1902.TimeTicks(initializer))

### Opaque type

### pysnmp.proto.rfc1902.Opaque(initializer)

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.proto.rfc1902.Opaque(initializer))

### Counter64 type

### pysnmp.proto.rfc1902.Counter64(initializer)

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.proto.rfc1902.Counter64(initializer))

### Bits type

### pysnmp.proto.rfc1902.Bits(initializer)

[View source](https://github.com/pysnmp/pysnmp/search?q=pysnmp.proto.rfc1902.Bits(initializer))


---
_Mirrored from the repo's Sphinx docs: [`docs/api-reference.rst`](https://github.com/pysnmp/pysnmp/blob/main/docs/source/docs/api-reference.rst)._
