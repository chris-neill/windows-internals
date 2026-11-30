# From a USB configuration descriptor to a pipe

[Device Stacks and the Life of an I/O Request](../../06-device-stacks-and-the-life-of-an-io-request.md)

When Windows enumerates a USB device, its configuration descriptor describes a configuration the device offers. A USB client driver selects a configuration and interface settings before submitting transfers on the corresponding data pipes. A device node identifies the enumerated device. For a transfer, the driver needs the pipe returned for the selected endpoint.

### Read the descriptor set

On the WDM path, the USB stack retrieves the configuration descriptor with a control transfer on the default endpoint. The configuration header’s `wTotalLength` covers the complete descriptor set, including interface, endpoint and class-specific descriptors. A client retrieving the set can read the header first to size its buffer. When inspecting the returned bytes, bound the walk by the actual transfer length and use each descriptor’s `bLength` and `bDescriptorType` to reach and interpret the next record. [USB configuration descriptors](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/usb-configuration-descriptors)

| Source | Fields | What they identify |
| --- | --- | --- |
| Configuration descriptor | `bConfigurationValue`, `bNumInterfaces` | The configuration value used for selection and its interface count. |
| Interface descriptor | `bInterfaceNumber`, `bAlternateSetting`, `bNumEndpoints` | One setting of one interface and the number of endpoints it describes, excluding the default control endpoint. Two settings can share the same interface number. |
| Endpoint descriptor | `bEndpointAddress`, `bmAttributes`, `wMaxPacketSize` | The endpoint number and direction, transfer type, and encoded packet-size information for that endpoint. Interpret the size with the device speed and transfer type. |
| Select-configuration result | `USBD_INTERFACE_INFORMATION.Pipes[i]` | A `USBD_PIPE_INFORMATION` entry for a pipe opened under the selected setting. Its `EndpointAddress` can be matched to the descriptor; its `PipeHandle` is the opaque value the driver supplies on later transfers. |

### Follow the selection into a transfer

A WDM client can build a select-configuration USB request block (URB) with `USBD_SelectConfigUrbAllocateAndBuild` and submit it to the USB stack using `IOCTL_INTERNAL_USB_SUBMIT_URB`. After successful selection, inspect the returned interface information. For example, descriptor address `0x81` denotes endpoint 1, IN (device to host). To identify a later bulk read on that endpoint, match the bulk transfer URB’s pipe handle to the successful selection’s pipe entry, then check the direction and completed length. Record subsequent configuration or alternate-setting changes before applying that association to a later trace. [Selecting a configuration](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/how-to-select-a-configuration-for-a-usb-device) · [Returned interface information](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/usb/ns-usb-_usbd_interface_information)

A MIDI client trace can show another buffer above this transport. In the Kernel Streaming looped MIDI interface, `KSMIDILOOPED_REGISTERS` provides pointers to the stream’s read and write positions. Those positions describe progress through the MIDI buffer. A USB transfer’s status and byte count belong to its URB. The two interfaces can describe different portions of the same workload and have different completion rules. [MIDI looped-streaming properties](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ksmedia/ne-ksmedia-ksproperty_midiloopedstreaming)
