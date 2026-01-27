
## If You **Don’t** See the Console Message

- **Votifier is not listening or port is blocked**
  - Ensure the votifier plugin is loaded (check `/plugins` or `plugins` command).
  - Confirm the **host/IP** and **port** are correct and **not used** by anything else.
  - Open the port on your host/provider firewall and any OS firewall.

- **Keys / Token mismatch**
  - If using token mode (NuVotifier), make sure the vote site or tester uses the **same token**.
  - If using RSA keys, regenerate (2048-bit) and update the public key on the voting site.
  - If keys become corrupted, delete the RSA folder and let the plugin regenerate them.

- **Wrong bind address**
  - On shared hosts or containers, set Votifier to bind to the actual interface or `0.0.0.0` depending on your host setup.

- **Proxy networks**
  - Votifier should only run **on the proxy (Bungee/Velocity)**.  
  - Backend servers do **not** need Votifier.
  - Make sure your tester sends to the **proxy’s IP and port**, not a backend.

- **ServiceSite mismatch**
  - Use `/av servicesites` after a test vote to view the exact service name received.
  - Match that string exactly in `VoteSites.yml -> ServiceSite`.

- **Player / UUID edge cases**
  - If using Floodgate/Bedrock, ensure `BedrockPlayerPrefix` is configured correctly.
  - Check that your `OnlineMode` and `AllowUnJoined` settings match your player setup.

- **Still no luck?**
  - Enable debug mode in Votifier or VotingPlugin.
  - Retry a test vote and check console output for “Received vote record” or connection issues.

> ⚠️ **Note:** VotingPlugin will not function without a working Votifier setup.  
> If you don’t see the specific VotingPlugin message above, fix Votifier first before troubleshooting VotingPlugin.
