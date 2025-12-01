# n8n

This page describes how to install and configure n8n.

## Installation

You can install n8n using npm:

```bash
npm install n8n -g
```

## Running n8n

Once installed, you can start n8n with the following command:

```bash
n8n
```

## Configuring with ngrok

To expose your local n8n instance to the internet, you can use ngrok.

1.  Install ngrok by following the instructions on their website: [https://ngrok.com/download](https://ngrok.com/download)
2.  Start a new tunnel:

    ```bash
    ngrok http 5678
    ```
3.  ngrok will provide you with a public URL that you can use to access your n8n instance.

## Adding HTTP Nodes

1.  In the n8n UI, click the "+" button to add a new node.
2.  Search for "HTTP Request" and select it.
3.  Configure the node with the desired URL, method, and other parameters.
4.  Connect the node to other nodes in your workflow.
