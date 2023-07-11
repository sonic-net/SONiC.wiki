
# SAI 1.6.3 Release Notes

The Switch Abstraction Interface defines the APIs to provide a vendor-independent way of controlling forwarding elements, such as a switching ASIC, an NPU or a software switch in a uniform manner.

This section describes the SAI changes done for existing features, and various bug fixes mentioned below.


# 1. Feature Enhancements


### sairouterinterface.h	

In this release, the sai router interface type for system port has been modified as mentioned below


```
   SAI_ROUTER_INTERFACE_ATTR_TYPE
   
    @condition SAI_ROUTER_INTERFACE_ATTR_TYPE == SAI_ROUTER_INTERFACE_TYPE_PORT or SAI_ROUTER_INTERFACE_ATTR_TYPE == SAI_ROUTER_INTERFACE_TYPE_SUB_PORT
	
```
			
