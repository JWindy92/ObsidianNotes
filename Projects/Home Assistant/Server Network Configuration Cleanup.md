## Objective

Remove the dual-IP configuration on the Arch Linux server and configure it to use `10.0.0.237` as its sole IPv4 address.

No router changes required.

## Current Configuration

- Server: `widma-server`
- Network interface: `enp170s0`
- NetworkManager profile: `Wired connection 1`
- Current manually configured address: `10.0.0.237/24`
- Current DHCP address: `10.0.0.203/24`
- Gateway: `10.0.0.1`
- DNS: `75.75.75.75`, `75.75.76.76`
- MAC address: `78:55:36:01:94:D1`

## Before Starting

- [ ] Connect a monitor and keyboard to the server.
- [ ] Confirm SSH access works.
- [ ] Verify `10.0.0.237` is not assigned to another device.
- [ ] Keep physical console access available throughout the procedure.

## Step 1 — Record Current Configuration

Run:

    ip -4 addr show dev enp170s0
    ip route
    nmcli connection show "Wired connection 1"

Save the output for reference.

## Step 2 — Identify and Back Up NetworkManager Profile

Find the actual profile filename:

    sudo ls -l /etc/NetworkManager/system-connections/

Back up the profile. Adjust the filename if necessary:

    sudo cp "/etc/NetworkManager/system-connections/Wired connection 1.nmconnection" \
      /root/wired-connection-1.backup

Verify the backup exists:

    sudo ls -l /root/wired-connection-1.backup

Do not continue until the backup succeeds.

## Step 3 — Configure Static IPv4

Run:

    sudo nmcli connection modify "Wired connection 1" \
      ipv4.method manual \
      ipv4.addresses 10.0.0.237/24 \
      ipv4.gateway 10.0.0.1 \
      ipv4.dns "75.75.75.75 75.75.76.76"

This disables DHCP for this connection.

## Step 4 — Apply Configuration

Run:

    sudo nmcli connection up "Wired connection 1"

Expect SSH to disconnect briefly.

If SSH does not reconnect, use the physical console to troubleshoot.

## Step 5 — Verify Network Configuration

Run:

    ip -4 addr show dev enp170s0
    ip route
    nmcli device show enp170s0

Expected results:

- Only `10.0.0.237/24` assigned to `enp170s0`.
- Default gateway is `10.0.0.1`.
- No DHCP-assigned `10.0.0.203` address.

Test connectivity:

    ping -c 4 10.0.0.1
    ping -c 4 1.1.1.1
    ping -c 4 google.com

## Step 6 — Verify Services

Run:

    docker ps
    docker inspect HomeAssistant --format '{{.State.Status}}'

Confirm:

- SSH works using `10.0.0.237`.
- Docker containers are running.
- Home Assistant is accessible.
- Other hosted services remain accessible.

## Step 7 — Recheck Wemo Errors

Review recent Home Assistant logs:

    docker logs --since 10m HomeAssistant 2>&1 | grep -i wemo

Determine whether the Wemo SSDP errors persist.

Note: Removing the dual-IP configuration may help, but we have not established that it is the cause of the Wemo errors.

## Rollback Procedure

If the network configuration fails, use the physical console.

Restore the original NetworkManager profile:

    sudo cp /root/wired-connection-1.backup \
      "/etc/NetworkManager/system-connections/Wired connection 1.nmconnection"

    sudo chmod 600 \
      "/etc/NetworkManager/system-connections/Wired connection 1.nmconnection"

    sudo nmcli connection reload
    sudo nmcli connection up "Wired connection 1"

Recheck connectivity.

## Important Precautions

- Do not perform this procedure remotely without physical recovery access.
- Do not modify Docker networking.
- Do not modify Home Assistant configuration.
- Do not modify router settings.
- Do not alter the old Raspberry Pi or Z-Wave configuration.

The only intended change is the server's IPv4 configuration through NetworkManager.