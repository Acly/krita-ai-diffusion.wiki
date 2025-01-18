> [!IMPORTANT]
>
> **User documentation has moved!**
>
> You can find an updated version at [docs.interstice.cloud/custom-graph](https://docs.interstice.cloud/custom-graph)


# Custom Workflow Guide

Custom workflows allow you to design node graphs in ComfyUI and run them from Krita.
Images, layers, selections and masks can be exchanged, and important parameters can
be exposed.

![Example of using a basic node graph connected to Krita](https://github.com/user-attachments/assets/894b8936-e1ec-4492-b8fa-27b89e9b68d9)

## Introduction

### Why custom workflows?

Most of the plugin functionality focuses on providing basic but very flexible tools
that mesh well with digital painting techniques. But there are also a vast number
of rather specific AI models, algorithms and parameters, which may save a lot of work
in certain scenarios. Custom workflows allow you to integrate those into Krita.

### Who can use custom workflows?

To use custom workflows you need to use a managed or custom
(local/remote) ComfyUI server installation and have plugin version 1.26.0 or later installed.

To _author_ workflows, knowledge of ComfyUI and basic understanding of image diffusion
technology is required.

But anyone can _use_ workflows shared by others: import them in Krita
and tweak its parameters directly in the UI.

### How does it work?

In a nutshell, a custom workflow is a ComfyUI workflow with special placeholder nodes.
You design the workflow in ComfyUI's web interface, but you execute it from within Krita.
The plugin will generate a custom UI for each workflow, and connect placeholders with the
real input and output.

> [!NOTE]
>
> You can use workflows directly from your browser tab. They will synchronize and run automatically
> on any changes you make. But you cannot execute them from Comfy's web UI.


## The Custom Workspace

You run custom node graph workflows from the Graph workspace.

![The custom Graph workspace](https://github.com/user-attachments/assets/c5ec29fc-097a-4446-b6d9-19a127a0d045)

### Importing workflow files

You can import workflows from files. Workflow files are just ComfyUI workflows (_*.json_) which
contain at least a `Krita Output` node.

![Use the Import File button to open workflow files](https://github.com/user-attachments/assets/2c3603ec-afda-49e6-9519-ca68f68465ec)

Workflows are stored in the _workflows_ folder in your [user data folder](https://github.com/Acly/krita-ai-diffusion/wiki/Common-Issues#where-are-plugin-and-user-files-located).

### Connecting to Web UI

Clicking the ComfyUI Web button will launch your browser and navigate to the ComfyUI instance
the plugin is connected to (skip this if you already have it open). To use the workflow
currently loaded in the web UI you have to at least create a `Krita Output` node - after you do
the instance can be selected from the drop-down.

![Button to open a browser tab for editing workflows](https://github.com/user-attachments/assets/61b44bbf-0de3-4dc1-b5bf-a6daca0fcf81)

### Exporting workflows

Use the save button to export the current workflow as a file. This is roughly equivalent to
using the _Export (API)_ option from the Web UI, which will also work. The _Export_ option
(not API) from Web UI also works to some extent, but is not recommended. UI-specific features
like "bypass" may not work after import.

![Export workflows in Krita or ComfyUI](https://github.com/user-attachments/assets/6b2f3dff-fd67-4356-8cbf-c8b688327305)


## Creating Workflows

This section focuses on special nodes that are used to interact with Krita.

### Output

![Krita Output node](https://github.com/user-attachments/assets/37d63623-dc0a-43d1-96a5-4aa4873b9547)

The most important node is `Krita Output`. It enables workflow synchronization and
allows Krita to receive images. Simply use it as a sink node for your results
in place of nodes like `Save Image` or `Preview Image`.

Technically no other nodes are needed to use a workflow from Krita. You can also
have multiple outputs, or pass batches of images to the output node, although in
_Live_ mode only the first result will be shown.

### Canvas

![Krita Canvas node](https://github.com/user-attachments/assets/bb867148-7299-40fb-90d8-4d505e91a9bc)

This node provides information about the Krita document / canvas. It gives you the
current image (ie. "what you see", all visible layers). But even if you don't need
the image in your workflow, you most likely want to use this node to get the
canvas resolution.

|                 Text-to-Image                  |                 Image-to-Image                 |
| :--------------------------------------------: | :--------------------------------------------: |
| ![Example](https://github.com/user-attachments/assets/ac719653-613c-4cba-9736-ed2e828ebb1a) | ![Example](https://github.com/user-attachments/assets/81fcfdec-e174-4504-8b80-20053bae2ad1) |

> [!WARNING]
>
> Outputs from diffusion models always use a resolution that is a multiple of 8, 16 or 64.
> If the Krita canvas doesn't match, you may have to additionally crop or resize the diffusion result
> right before sending it to `Krita Output` to match the expected resolution.

### Parameters

![Parameters of various types are exposed as custom UI](https://github.com/user-attachments/assets/248633b0-e80d-4c76-afef-405777639337)

For each custom workflow the Plugin generates a complementary UI, so important parameters can be
tweaked directly from Krita. Which parameters are exposed is explicit: you create a `Parameter`
node for each. This allows you to assign a name and tweak UI elements (eg. define slider range).

All values that can be configured in node widgets can be converted into parameters.
In the Web UI, use _Right click > Convert Widget to Input_ on a node. Then connect it to
a parameter node. It will automatically match the type and name of the parameter and
create the corresponding UI on Krita side.

#### Parameter Order and Groups

![Parameter order and grouping](https://github.com/user-attachments/assets/478164d4-5260-45a0-8b1f-829df469d6d6)

To define in which **order** parameters should appear, prefix them with a numeral like `1. `, `2. `, and so on.
The number is displayed, but it's used to sort the parameters. The absolute value of the numbers does not matter,
only their relation to each other (gaps are fine).

To create **groups**, use a forward slash `/` to separate group name from parameter name. For example `My Group/My Parameter`.
You can also choose the order in which groups appear, as well as parameters within them. Groups can not be nested.


### Selection and Layers

![Krita Layer and Selection nodes](https://github.com/user-attachments/assets/efa9b67a-34da-41df-aea1-20314d2000ec)

Individual layers can be used inside custom workflows. The `Krita Image Layer` node will
add a UI widget to select an RGB layer, while `Krita Mask Layer` is for selection and
transparency masks.

You can build inpaint workflows similar to the ones integrated in the Plugin by reading
the current selection with the `Krita Selection` node. The selection can be used like
a mask.


### Style

![Krita Style node](https://github.com/user-attachments/assets/05095770-f3f2-4ef2-8a2a-a5e1c12f6600)

In the Plugin, Styles are a way to define and reuse a set of models and settings.
It's possible to use one (or more) Styles in custom workflows by adding the `Krita Style`
node. It will load the configured model (checkpoint, diffusion model or GGUF) as well
as Clip and VAE. It also applies LoRA and model settings like clip skip.

Prompt templates configured in the Style are exposed as text - you will probably want
to merge them with a flexible input prompt inside your workflow before encoding them.
Sampler settings are exposed to the workflow as names, they can be used as input to
nodes like `KSampler`.

> [!NOTE]
> Some samplers like _AlignYourSteps_ are not available as names
> and need to be modeled in the workflow explicitly.

### Send Text

![Send Text node](https://github.com/user-attachments/assets/42bff5a2-bccc-49d6-badc-3251bc14d25b)

This node allows you to send any information to the Plugin as text.


## Example Workflows

* [Custom Workflow Example.json](https://github.com/user-attachments/files/17437319/Custom.Workflow.Example.json)
