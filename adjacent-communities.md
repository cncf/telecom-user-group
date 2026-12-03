# Adjacent Communities

This page collects the communities working together with the CNCF Telecom End User Group.

```mermaid
erDiagram
    "CNCF Telecom End User Group" ||--|| "Cloud Native Telco Forum (CNTF)" : Collaborates
    "CNCF Telecom End User Group" ||--|| "Sylva" : Collaborates
    "Cloud Native Telco Forum (CNTF)" ||--|| "Sylva" : Collaborates
    CNTi ||--|| "Sylva" : "Contributes, collaborates"
    "CNCF Telecom End User Group" ||--|| "CNCF Projects" : "Contribute, collaborate"
    "CNCF Telecom End User Group" ||--|| "CNCF End User Community" : "Collaborate"
    "Cloud Native Telco Forum (CNTF)" {
        requirements ✅
        architecure ✅
    }
    Sylva {
        implementation ✅
        validation ✅
    }
    CNTi {
        validation ✅
        certification ✅
    }
    "CNCF Projects" {
        implementation ✅
    }

```

### [Cloud Native Telco Forum (CNTF)](https://swisscom.github.io/CNTF/index.html#/)

Cloud Native Telco Forum (CNTF) is a group of eager Operators and ISVs to accelerate the cloud native transformation
journey in telecommunications. CNTF is organized by Swisscom. 

### [Cloud Native Telecom Initiative (CNTi)](https://lfnetworking.org/cloud-native-telecom-initiative/)

The CNTi is aimed at accelerating the adoption of Cloud Native technology for networking (as expressed in documents such
as the recent
[NGMN Cloud Native Manifesto](https://www.ngmn.org/highlight/ngmn-publishes-cloud-native-manifesto.html)) to meet the
needs of both vendors and service providers while avoiding fragmentation and creating a unified conformance program. It
will start by building on the work of the existing CNCF CNF Certification, CNF Test Suite, and LF Networking’s
Anuket Project. CNTi is part of [LF Networking](https://lfnetworking.org/). 

### [Sylva](https://sylvaproject.org/)

The Sylva project releases a cloud software framework tailored for telco and edge requirements that address the
technical challenges of the industry layer of this ecosystem. Additionally Sylva develops a reference implementation of
the cloud software framework and create a validation program for such implementations. Sylva is part of
[Linux Foundation Europe](https://linuxfoundation.eu/).  

## Past communities

### Anuket

Anuket was started as a merger of CNTT and OPNFV. CNTT provided the specificaitons and reference arfitectures while
OPNFV had the testing and implementation. Gradually the focus shifted to tesintg and specification only. 

In 2026 the Anuket project was archived, its functest sub-project is still used in CNTI and Sylva. 

### Common NFVI Telco Task Force (CNTT)

The main motivation of CNTT is to reduce the time and cost for VNF Certifications. The current bottleneck is that there
is no limit on the number of VIM/NFVIs on which the VNF certifications to be performed and the base VIM services. This
needs a standardization of VIM/NFVI.

CNTT was started by telecom operators and they are engaged for the standardization. Vendors are also participating. The
result standardized VIM/NFVI still should be able to serve as a basis for telco workloads. 

CNTT merged with OPNFV and become Anuket Speficiations.

### OPNFV

OPNFV was started as an industry effort to harmonize and standardize OpenStack deployments. Later it evolved into a
fora of specification, implementation and testing projects. Both addressing different problem domains of telecom and
cloud. OPNFV merged with CNTT and become Anuket.