The integration discovers printers using a specific two-step UDP communication process that relies on two distinct ports:

1.  **Broadcast (Port 3000):** Home Assistant sends a "hello" message as a UDP broadcast from its IP address on port `3000`.
2.  **Response (Port 3030):** Any Elegoo printers that receive this message reply directly to the Home Assistant device's IP address on port `3030`.

This process is followed **even if you manually specify the printer's IP address**.

The problem is that routers and firewalls typically block this type of communication between different subnets by default. The initial broadcast from Home Assistant may not reach the printer's network, and even if it does, the printer's reply is likely to be blocked on its way back to Home Assistant.

---

To make this work, you must create firewall rules that allow this specific two-way "conversation" between your Home Assistant instance and your Elegoo printer. **You need to ensure BOTH ports are open for communication between the two devices.**

While configurations vary between network hardware, the principle is to create a rule that allows traffic between the specific IP addresses of your devices on both ports.

Your firewall rule should be configured to allow:

* **Protocol:** UDP
* **Source IP:** IP of your Elegoo printer
* **Destination IP:** IP of your Home Assistant instance
* **Destination Ports:** `3000` AND `3030`

And/or:

* **Protocol:** UDP
* **Source IP:** IP of your Home Assistant instance
* **Destination IP:** IP of your Elegoo printer
* **Destination Ports:** `3000` AND `3030`

The most effective approach is to create a rule that allows UDP traffic to pass freely **in both directions** between the printer's IP and the Home Assistant IP on ports `3000` and `3030`. This ensures that both the initial "hello" and the subsequent reply can traverse the subnets without being blocked.