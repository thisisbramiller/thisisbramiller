# Branden Miller

I'm a Director of DevOps Engineering in financial services. Most of my career has been moving legacy systems onto new platforms: SVN to GitHub, Java 6 to Java EE 8, on-prem to Azure. I've done it in healthcare, government and logistics.

I started as a full-stack developer in Java, Rails and React. Now I work in Terraform, Ansible, CI/CD and cloud infrastructure.

## Open source

- **[terraform-provider-unifi #335](https://github.com/ubiquiti-community/terraform-provider-unifi/pull/335)**: `mgmt_network_id` was never sent in the device update, so applies that set it failed. I traced it to the request body, fixed it and added a regression test.
- **[terraform-provider-unifi #330](https://github.com/ubiquiti-community/terraform-provider-unifi/pull/330)**: documented the VLAN tagging order that keeps a device from losing its management connection.
- **[monarch-mcp-server #17](https://github.com/robcerda/monarch-mcp-server/pull/17)**: added setup docs for Claude Code.
- **[open-issue](https://github.com/thisisbramiller/open-issue)**: a GitHub Action I wrote that opens issues from a workflow. [Giant Swarm forked and extended it](https://github.com/giantswarm/open-issue) for their docs repo.

My day-to-day infrastructure code lives on a private GitLab. What's here is what I can share.
