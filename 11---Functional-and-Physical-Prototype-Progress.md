# 11 - Functional and Physical Prototype Progress

Gallery Echoes combines a mobile gallery interface with an exploration of physical colour feedback. The current prototype supports artwork browsing, personal colour responses and optional encounters with other perspectives. Its digital, physical and social components have different implementation boundaries, described below.

## Access the prototype

- [Open the public mobile prototype](https://gallery-echoes-mobile.netlify.app/)
- [Frontend source and assets](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/tree/main/Protoytpe)
- [Mobile usage and connection instructions](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Protoytpe/MOBILE-SETUP.md)

The public prototype can be opened without an account or a connection to the physical device. A phone or computer can be used to explore the interface.

Physical light control requires a compatible powered Nano ESP32 and a separate connection to its local Wi-Fi network.

## Functional frontend

The React/Vite application contains 24 screen routes. Implemented interactions include:

- A short first-use guide that visitors can skip or revisit.
- Artwork browsing, collection pages and a gallery-map preview.
- Selecting and submitting a personal colour response.
- Confirmation identifying the selected colour and artwork.
- Optional browsing of illustrative visitor responses without submitting an Echo.
- An expandable “Look Again” suggestion and options to continue exploring.
- Sketch selection, image preview and session-based sharing and likes.
- A colour studio with colour selection, brightness and light-power controls.
- Quiet mode and an optional on-screen vibration preview.

These features allow visitors to explore the intended interaction flow, but not every displayed action represents a connected physical or shared service.

## Data and simulation boundaries

| Component | Current implementation |
|---|---|
| Personal artwork Echoes | Submitted colour choices are saved in the current browser using local storage. They are not published to other visitors. |
| Guide and feedback preferences | Guide completion, quiet-mode and vibration-preview preferences are saved locally when browser storage is available. |
| Light settings | Colour-studio settings are saved locally. Online and device-hosted pages use separate browser origins and do not automatically synchronise their stored data. |
| Sketch uploads and likes | Held in the current page's memory and reset on reload. They are not uploaded to a shared community service. |
| Other visitors’ responses | Prepared examples illustrate the intended social experience; they are not live contributions from connected visitors. |
| Abstract visual compositions | Use prepared local assets rather than a live generative AI service. |
| NFC, team pairing and indoor location | Simulated interactions rather than connections to NFC hardware, other wristbands or a positioning service. |
| Vibration | An on-screen preview, not verified physical haptic feedback. |

When local storage is unavailable, relevant interactions can continue using temporary session state, but persistence is not guaranteed.

## Physical colour-feedback development

Team records describe an initial attempt to control an external LED strip. After difficulties with that approach, development shifted to the Arduino Nano ESP32's onboard RGB light.

The team reported establishing a Wi-Fi connection through which a phone could control the light colour. This provides a physical demonstration of translating a digital colour choice into visible light.

Firmware is available in the repository:

- [Direct RGB-control firmware](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Arduino%20Code/gallery_echoes_wifi.ino)
- [Device-hosted application firmware](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/tree/main/Protoytpe/firmware/gallery_echoes_wifi)
- [Firmware setup and upload instructions](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Protoytpe/firmware/README.md)

The device-hosted version is an additional firmware option. Its availability does not establish which version is installed on the demonstration device. The recommended public-web workflow can retain an existing, working light-control installation.

The implemented hardware target is the onboard RGB LED. This should be distinguished from a finished wristband with an integrated light strip, physical vibration and a validated wearable enclosure.

## Using the physical light

1. Open the public prototype and enter the colour studio. Colour changes initially provide an on-screen preview.
2. To use the physical light, select **Connect a wristband** and follow the connection instructions.
3. In the phone's Wi-Fi settings, join the device's **GalleryEchoes** network.
4. Return to the online page and select **Open wristband controls**. This opens the device-hosted control page in a new tab.
5. Use that page to control the connected light.
6. Close the device-control tab or switch back to the original Gallery Echoes tab to continue exploring.

Opening the device link does not confirm that the connection or colour change succeeded. The public page does not automatically switch Wi-Fi networks or verify the emitted light.

The device network may have no internet access. Restore mobile data or ordinary Wi-Fi when online resources need to reload; keeping the original tab open does not guarantee that the public application works fully offline.

## Social and multi-user scope

The prototype communicates a social concept through anonymous colour responses, illustrative visitor perspectives and optional sketch browsing.

However, the current frontend does not synchronise contributions between separate visitors. A colour saved on one phone does not automatically become visible on another phone, and simulated team pairing does not establish a real connection between devices.

The phone-to-light demonstration therefore establishes a device interaction, rather than proving the complete multi-user experience. Demonstrating how one visitor encounters another visitor's actual contribution remains an important task for the final exhibition.

## Verification and remaining work

The repository provides frontend code, firmware and software-checking scripts. Their presence does not independently verify the behaviour of the final exhibition setup.

The final demonstration still needs to confirm:

- The software and firmware versions actually being used.
- Unassisted completion of the mobile-to-device connection workflow.
- Physical colour, brightness and light-off behaviour.
- Comfort, viewing angle and the effect of the light on nearby visitors.
- A meaningful multi-user interaction, with simulation clearly identified.

Interview feedback should inform these checks, but reported preferences should not be treated as proof that later changes have already been tested.

## Related documentation

- [[08 - Prototype Evaluation]]
- [[09 - Evaluation Findings]]
- [[10 - Design Changes]]
- [[12 - Challenges and Limitations]]
- [[Internal Stand-up Records]]