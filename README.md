# MYRTUS Safe Traffic Management (mobility use case): a TOSCA Designer example

This repository is a [Modelio](https://github.com/ModelioOpenSource/Modelio) project. It models **Safe Traffic
Management**, the MYRTUS mobility use case: a smart traffic intersection, in TOSCA with
[TOSCA Designer](https://github.com/Modelio-R-D/ToscaDesigner). It also holds the attack tree of the intersection,
made with the Attack Tree Designer module.

Use it as learning material once you know the basics. Besides node types and node templates, it shows:

- **policies and triggers**, the runtime rules an orchestrator applies (placement, performance, scaling);
- **enumerations** for qualitative levels such as data sensitivity;
- **security countermeasures** in the topology, and the **attack tree** they answer.

| | |
| --- | --- |
| Modelio | Open Source 5.4.1 |
| TOSCA Designer | 0.6.01 (included in the project) |
| TOSCA output | TOSCA Simple Profile in YAML 1.3 (2.0 on request) |
| Use case partner | TNO |
| Other MYRTUS use cases | [Face Application](https://github.com/Modelio-R-D/MyrtusFaceAppToscaDesigner) (start there), [Healthcare](https://github.com/Modelio-R-D/Myrtus-Healthcare-Use-Case) |

New to TOSCA Designer? Start with the tutorial
[Your first topology](https://github.com/Modelio-R-D/ToscaDesigner/blob/main/docs/Usage.md#your-first-topology),
then the [Face Application](https://github.com/Modelio-R-D/MyrtusFaceAppToscaDesigner), which explains node types,
node templates and the CSAR export step by step. This page builds on them.

## Contents

- [The application](#the-application)
- [Open the project](#open-the-project)
- [A tour of the Modelio window](#a-tour-of-the-modelio-window)
- [The overview diagram](#the-overview-diagram)
- [Step 1: the node types](#step-1-the-node-types)
- [Step 2: the topology](#step-2-the-topology)
- [Step 3: policies and triggers](#step-3-policies-and-triggers)
- [Step 4: security, from the attack tree to the topology](#step-4-security-from-the-attack-tree-to-the-topology)
- [Step 5: export the CSAR](#step-5-export-the-csar)
- [Try it yourself](#try-it-yourself)
- [Repository structure](#repository-structure)
- [License](#license)

## The application

Cameras and sensors watch a road intersection. A chain of containerized services turns their data into warnings
for drivers and vulnerable road users:

| Service | What it does |
| --- | --- |
| `MyrtusCameraFeed` | the camera: 30 frames per second, 100 ms latency |
| `SensorTracker` | tracks the objects the camera and sensors see (with an ONNX / TensorFlow Lite model) |
| `MultisensorMerger` | merges the data of several sensors |
| `MapMatcher` | places the tracked objects on the intersection map |
| `CollisionPredictor` | predicts collisions |
| `RedLightDetection` | detects vehicles that run a red light |
| `IllegalTrajectoryDetection` | detects illegal trajectories |

All the services run on one compute node, `Myrtus-Compute_0`. Four security countermeasures protect the camera
feed and the tracker: `Hash`, `DigitalSignature`, `EncryptionDecryption` and `KeyExchangeMechanism`.

## Open the project

1. Install Modelio Open Source 5.4.1: see
   [TOSCA Designer installation](https://github.com/Modelio-R-D/ToscaDesigner/blob/main/docs/Installation.md#downloads).
   You do not need to install any module: the project brings its own copies of TOSCA Designer and Attack Tree
   Designer (in `data/backups/modules`), and Modelio loads them when it opens the project.
2. Put the project in your Modelio workspace folder: `C:\Users\<you>\modelio\workspace` on Windows,
   `~/modelio/workspace` on Linux. Either way works:
   - **Without Git:** at the top of this page, click **Code > Download ZIP**. Extract the ZIP (on Windows:
     right-click it, **Extract All**). Take the folder that contains `project.conf` (it is named
     `SafeTraffic_TNO_02052025-main`), move it into the workspace folder, and rename it
     `SafeTraffic_TNO_02052025`.
   - **With Git:**

     ```sh
     cd ~/modelio/workspace
     git clone https://github.com/Modelio-R-D/SafeTraffic_TNO_02052025.git
     ```

3. Start Modelio. **SafeTraffic_TNO_02052025** is listed in the workspace: double-click it to open it. If Modelio
   was already running, use **File > Switch workspace** on the same folder, or restart it.

If Modelio cannot open the project and reports an index error (for example "page header magic not OK"), close
Modelio, delete the `.runtime` folder and every `.index` folder under `data`, and open the project again. They are
caches: Modelio rebuilds them.

## A tour of the Modelio window

![The Modelio window on the topology diagram, with SensorTracker selected](docs/images/ui-trafficapplication-topology.png)

- **The model browser** (left). The TOSCA model is the package `example.eu.myrtus.nodetypes` (blue icon), in
  `MYRTUS-MobilityUC`. It contains:
  - the topology, `TrafficApplication`, with its node templates and its `Policies`;
  - four enumerations (`DataIntegrityLevel`, `DataSensitivityLevel`, `ThroughputLevel`,
    `EnergyConsumptionLevel`, with the values `low`, `medium` and `high`);
  - the node types (T icon);
  - the diagrams: **TrafficApplication overview**, **topology**, **node types** and **policies**.
- **The diagram** (center), with its **palette** on its left: here the topology palette, with **Templates**,
  **Artifacts**, **Requirement**, **Parameters**, **Attributes** and **Capabilities**.
- **The TOSCA Properties view** (bottom) shows the TOSCA fields of the selected element. Here `SensorTracker` is
  selected: its **Node Type** is `MyrtusSWComponent`. To change a field that takes a model element, click its value
  and press **Ctrl+Space**.
- **The Attack_Tree view**, a tab next to TOSCA Properties, belongs to Attack Tree Designer (see
  [Step 4](#step-4-security-from-the-attack-tree-to-the-topology)).

## The overview diagram

**TrafficApplication overview** puts the whole TOSCA model on one page: the policies on the left, the node types in
the middle, the topology on the right. The next steps zoom in on each part.

![The overview diagram](docs/images/trafficapplication-overview.png)

## Step 1: the node types

![The node types diagram](docs/images/trafficapplication-node-types.png)

This project defines its own four node types, in the namespace `example.eu.myrtus.nodetypes`:

| Node type | Properties | Requirement (needs) | Capability (offers) |
| --- | --- | --- | --- |
| `Myrtus-Compute` | | | |
| `MyrtusSWComponent` | `dockerImage`, `port` (both optional: `[0..1]`) | `connects` | `service` |
| `MyrtusCameraFeed` | `latency`, `frequency`, `maxCpuUsage` | `faceDetectionService` | `WebService` |
| `MyrtusSecurityCounterMeasure` | `securityLevel` | | |

Select a node type to see its description and what it derives from. `Myrtus-Compute`, for instance, is derived
from the TOSCA normative type `Compute`:

![Myrtus-Compute selected: derived from Compute](docs/images/ui-trafficapplication-policies.png)

`MyrtusSWComponent` is the type of every service of the chain. Its `connects` requirement and its `service`
capability are what lets one service connect to another. In the CSAR it reads:

```yaml
node_types:
  example.eu.myrtus.nodetypes.MyrtusSWComponent:
    description: "This is an example of a specialization made to represent Myrtus SW components. ..."
    properties:
      dockerImage:
        type: string
        description: "An URI pointing to the docker image to be deployed."
        required: false
      port:
        type: integer
        description: "The port to be opened in the container"
        required: false
        default: 1234
    requirements:
      - connects:
          capability: tosca.capabilities.Endpoint
          relationship: tosca.relationships.ConnectsTo
          occurrences: [ 0, UNBOUNDED ]
    capabilities:
      service:
        occurrences: [ 0, UNBOUNDED ]
        type: tosca.capabilities.Endpoint
```

`[0..1]` in the diagram becomes `required: false`.

TOSCA Designer also brings ready-made MYRTUS node types (`MyrtusSWComponent`, `MyrtusCompute`...), described in
[MYRTUS TOSCA node types](https://github.com/Modelio-R-D/ToscaDesigner/blob/main/docs/TOSCA-Node-Types.md). This
project predates them and defines its own; a new project would derive from them.

## Step 2: the topology

![The topology diagram](docs/images/trafficapplication-topology.png)

How to read it:

- **Twelve node templates.** The seven services, the compute node `Myrtus-Compute_0` (at the bottom) and the four
  countermeasures (in orange, at the top).
- **HostedOn** links (`con_HostedOn_1` to `_7`) put every service on `Myrtus-Compute_0`.
- **ConnectsTo** links (`con_ConnectsTo_0` to `_4`) are the data flow: the camera feed goes to `SensorTracker`;
  `MapMatcher` and `MultisensorMerger` feed it, and `MapMatcher` also feeds `CollisionPredictor` and
  `IllegalTrajectoryDetection`.
- **AttachesTo** links (`con_AttachesTo_0` to `_8`) attach each countermeasure to what it protects (see
  [Step 4](#step-4-security-from-the-attack-tree-to-the-topology)).
- **Properties and metadata.** Lines with a **P** icon are TOSCA properties (`dockerImage`, `port`). Lines with an
  **M** icon are metadata: `dataSensitivity` and `dataIntegrity` on the services, `throughputLevel` and
  `energyConsumptionLevel` on the compute node. Their types are the enumerations on the right of the diagram, which
  list the expected levels: low, medium, high.

Here is `SensorTracker` in the CSAR:

```yaml
    SensorTracker:
      type: example.eu.myrtus.nodetypes.MyrtusSWComponent
      metadata:
        onnxSpecFile: "demo.onnx"
        tensorFlowLiteSpec: "demo.tflite"
        dataIntegrity: "High"
        dataSensitivity: "Medium"
      properties:
        dockerImage: "ci.hesi.energy:5000/myrtus/sensor_tracker"
        port: "5557"
      requirements:
        - host:
            node: Myrtus-Compute_0
            relationship: con_HostedOn_7
            capability: host
        - connects:
            node: MyrtusCameraFeed
            relationship: con_ConnectsTo_0
            capability: WebService
```

Each arrow that leaves `SensorTracker` is one entry under `requirements`, named after the requirement of its node
type (`connects`) or the TOSCA requirement for that relationship (`host` for HostedOn).

## Step 3: policies and triggers

A **policy** is a rule that the orchestrator applies while the application runs. In TOSCA, a policy has a type,
the node templates it applies to (its **targets**), and **triggers**. A trigger says when to act (its
**condition**) and what to do (its **action**).

The topology holds a `Policies` box, also shown in its own diagram, **TrafficApplication policies**:

![The policies diagram](docs/images/trafficapplication-policies.png)

| Policy | Type | Condition | Action |
| --- | --- | --- | --- |
| `high_cpu_utilization_on_camera` | Placement | a camera's CPU above the edge threshold | migrate object detection to the fog node |
| `high_cpu_utilization_on_fog` | Performance | a fog node's CPU above the fog threshold | migrate object detection to the cloud |
| `edge_low_power_mode` | Performance | between 1:00 and 5:00 with low traffic | camera at 10 FPS, else 30 FPS |
| `high_traffic_scaling` | Scaling | traffic above the high threshold (15 min average) | scale up by 1 |
| `low_traffic_scaling` | Scaling | traffic below the low threshold (15 min average) | scale down by 1 |
| `camera_latency` | Performance | camera latency above 200 ms | camera at 10 FPS |
| `warning_delivery_delay` | Performance | warnings take more than 500 ms | give warning delivery a high priority |

Each policy box lists its trigger (lightning icon). Select a policy or a trigger: its description, targets,
condition and action are in the TOSCA Properties view. In the CSAR, the policies follow the node templates:

```yaml
  policies:
      - warning_delivery_delay:
          type: tosca.policies.Performance
          description: "Delay for warning users (drivers, vrus, etc) should be within 500ms of detected dangerous event"
          targets: [CollisionPredictor, RedLightDetection, IllegalTrajectoryDetection]
          triggers:
            warning_delivery_delay_trigger:
              condition: "warning_delivery_delay_ms > 500"
              action: "configure WarningDeliveryService: priority: high"
```

Conditions and actions are written as text: the orchestrator interprets them. In TOSCA 2.0 they become a boolean
expression and an activity (see
[Choosing the TOSCA version](https://github.com/Modelio-R-D/ToscaDesigner/blob/main/docs/Usage.md#choosing-the-tosca-version)).

## Step 4: security, from the attack tree to the topology

An **attack tree** breaks an attacker's goal down into the ways to reach it. The diagram **Attack tree** (made with
Attack Tree Designer, not TOSCA Designer) analyses the goal *Disruption of traffic flow at intersection due to
cyberattack*:

![The attack tree](docs/images/attack-tree.png)

- The goal is at the top. The gates below each node combine its children: here, any one child is enough.
- Three attack surfaces: the **cloud infrastructure**, the **edge devices** and the **sensor network**.
- Each leaf is a concrete attack (denial of service, man-in-the-middle, firmware tampering, data spoofing...), with
  a note naming its **countermeasure**.
- **Green** attacks are countered by one of the four countermeasures developed in MYRTUS (hash, encryption-decryption,
  key exchange, digital signature). **Beige** ones only have a proposed countermeasure (DDoS protection, malware
  detection by AI, side-channel secure library).

Attack Tree Designer has its own palette, with the **Attack Tree** tools (attacks, gates, countermeasures) and
**Notes**:

![The attack tree in Modelio, with the Attack Tree palette](docs/images/ui-attack-tree.png)

The countermeasures of the tree are in the TOSCA topology, as node templates of type
`MyrtusSecurityCounterMeasure`, attached (**AttachesTo**) to what they protect:

| Attack (tree) | Countermeasure (topology) | Attached to |
| --- | --- | --- |
| Data spoofing | `Hash`, `DigitalSignature` | `MyrtusCameraFeed`, `SensorTracker` |
| Man-in-the-middle, sensor sniffing, device tampering | `EncryptionDecryption` | `MyrtusCameraFeed` |
| Man-in-the-middle, firmware tampering | `KeyExchangeMechanism` | `MyrtusCameraFeed`, `SensorTracker` |

So the deployment carries its security design: the orchestrator receives the countermeasures with the services
they protect.

```yaml
    KeyExchangeMechanism:
      type: example.eu.myrtus.nodetypes.MyrtusSecurityCounterMeasure
      properties:
        securityLevel: ""
      requirements:
        - dependency:
            node: MyrtusCameraFeed
            relationship: con_AttachesTo_5
        - dependency:
            node: SensorTracker
            relationship: con_AttachesTo_2
```

The attack tree itself is not exported to the CSAR.

## Step 5: export the CSAR

1. In the model browser, right-click the TOSCA model package `example.eu.myrtus.nodetypes` and choose
   **TOSCA Designer > Export**.
2. Choose a folder and a file name ending in `.csar`, and click **Save**.

TOSCA Designer shows **Success**. The CSAR holds `TOSCA-Metadata/TOSCA.meta` and, in `_definitions/`, the topology
(`TrafficApplication.tosca`, with the node templates, relationship templates and policies) and one file per node
type.

To read it: the CSAR is a zip file. On Windows, copy it, rename the copy from `.csar` to `.zip`, right-click it and
choose **Extract All**; on Linux, `unzip TrafficApplication.csar -d TrafficApplication`. Then open
`_definitions/TrafficApplication.tosca` in any text editor. An older export (September 2025) is at the root of this
repository, as `SafeTraffic_TNO_10092025.csar` and unzipped in `SafeTraffic_TNO_10092025/`.

## Try it yourself

Five exercises, each independent of the others. After each one, export the CSAR
([Step 5](#step-5-export-the-csar)), open `_definitions/TrafficApplication.tosca`, and compare it with the expected
result. In a field that takes a model element (a type, a node, a relationship), click the value, press
**Ctrl+Space** and double-click your choice. The diagrams are under `example.eu.myrtus.nodetypes` in the model
browser: double-click one to open it.

If the export shows **CSAR file generated with problems** instead of **Success**, read the list: each line names
what to fix.

### 1. Add a policy

Goal: a policy that scales the compute node down at night, when there is little traffic.

1. Open the diagram **TrafficApplication policies**.
2. In the palette, under **Attributes**, click **Policy**, then click **inside the `Policies` box**, below the last
   policy. Type `night_scaling` and press Enter.

   The policy must be inside the box: a policy dropped next to it is not exported. To check, look in the model
   browser: `night_scaling` must be under `Policies`. If it is not, drag it onto `Policies` there.
3. Select `night_scaling`. In the **TOSCA Properties** view:
   - **Policy Type**: `Scaling` (Ctrl+Space; it is the TOSCA type `tosca.policies.Scaling`);
   - **Targets**: open the list and choose **Add Myrtus-Compute_0**.
4. Add its trigger. In the palette, under **Attributes**, click **Trigger**, then click inside `night_scaling`.
   Name it `night_scaling_trigger`.

   With TOSCA Designer 0.6.1, the policies diagram has no **Trigger** tool: drag `night_scaling` from the model
   browser into the diagram **TrafficApplication overview**, and use the **Trigger** tool of that diagram's
   palette, under **Policies**.
5. Select `night_scaling_trigger`, and fill in **Condition**: `traffic_density < 5` and **Action**:
   `scale_down: 1`.

Expected result, under `policies`:

```yaml
      - night_scaling:
          type: tosca.policies.Scaling
          targets: [Myrtus-Compute_0]
          triggers:
            night_scaling_trigger:
              condition: "traffic_density < 5"
              action: "scale_down: 1"
```

### 2. Move a service to another node

Goal: run `CollisionPredictor` on a second compute node, `Myrtus-Compute_1`.

A node template is hosted on one node, and here two elements say where: the **HostedOn** link drawn in the diagram
(`con_HostedOn_4`), and the `host` requirement modelled in the node template, which names that link. Both must
change.

1. Open the diagram **TrafficApplication topology**.
2. Add the new node: in the palette, under **Templates**, click **NodeTemplate**, then click next to
   `Myrtus-Compute_0`. Name it `Myrtus-Compute_1`. In the **TOSCA Properties** view, set its **Node Type** to
   `Myrtus-Compute`.
3. Delete the old link: right-click the HostedOn link from `CollisionPredictor` to `Myrtus-Compute_0`
   (`con_HostedOn_4`) and choose **Delete**.
4. Draw the new link: in the palette, under **Templates**, click **RelationshipTemplate**, click the name bar of
   `CollisionPredictor`, then the name bar of `Myrtus-Compute_1`. In the **TOSCA Properties** view, set its
   **Type** to `hostedOn` and its **Name** to `con_HostedOn_8`.
5. Update the requirement: select `host` in the **Requirements** box of `CollisionPredictor` (or in the model
   browser, under `CollisionPredictor`). Set its **Node** to `Myrtus-Compute_1` and its **Relationship** to
   `con_HostedOn_8`.

Expected result, in `CollisionPredictor`:

```yaml
      requirements:
        - host:
            node: Myrtus-Compute_1
            relationship: con_HostedOn_8
            capability: host
```

If you skip step 3 or step 5, `CollisionPredictor` ends up with two hosts: TOSCA Designer 0.6.2 reports it at
export ("hosted on 2 nodes"). If you skip the relationship type in step 4, the new link is exported as a
`dependency`, and the export reports a relationship template without a type.

### 3. Change a level

Goal: lower the data sensitivity of `RedLightDetection`.

1. Open the diagram **TrafficApplication topology**.
2. In `RedLightDetection`, select the line `dataSensitivity` (the **M** icon: a metadata).
3. In the **TOSCA Properties** view, set **Value** to `Low`. Type it exactly, with no space before or after: the
   value is exported as typed.

Expected result, in `RedLightDetection`:

```yaml
      metadata:
        dataSensitivity: "Low"
        dataIntegrity: "High"
```

### 4. Close a gap between the attack tree and the topology

Goal: the attack tree gives "DDoS protection service" as the countermeasure for denial of service, but the topology
has no such node template. Add it.

1. Open the diagram **TrafficApplication topology**.
2. In the palette, under **Templates**, click **NodeTemplate**, then click next to `Myrtus-Compute_0`. Name it
   `DDoSProtection`. In the **TOSCA Properties** view, set its **Node Type** to `MyrtusSecurityCounterMeasure`.
3. In the palette, click **RelationshipTemplate**, click the name bar of `DDoSProtection`, then the name bar of
   `Myrtus-Compute_0`. Set the link's **Type** to `attachesTo`.

Expected result, a new node template:

```yaml
    DDoSProtection:
      type: example.eu.myrtus.nodetypes.MyrtusSecurityCounterMeasure
      requirements:
        - dependency:
            node: Myrtus-Compute_0
            relationship: tosca.relationships.AttachesTo
```

### 5. Audit the topology

Right-click `example.eu.myrtus.nodetypes` in the model browser and choose **TOSCA Designer > Audit topology**. An
HTML report opens in your browser, with the architectural risks found. The model gives few hardware details about
`Myrtus-Compute_0`, so expect few findings.

Undo your changes before you pull a newer version of this repository, or work on a branch. If you downloaded the
ZIP, download it again to start over.

## Repository structure

```
.
├── project.conf                     the Modelio project descriptor
├── docs/images/                     the pictures of this page
├── SafeTraffic_TNO_10092025.csar    an earlier export (September 2025)
├── SafeTraffic_TNO_10092025/        the same, unzipped
└── data/
    ├── fragments/
    │   ├── SafeTraffic_TNO_02052025/ the model (.exml files)
    │   ├── MyrtusNodeTypes 2.0.00/  the MYRTUS node types
    │   ├── ToscaLibrary 0.0.05/     the TOSCA normative types
    │   └── ToscaDesigner/, AttackTreeDesigner/  the modules' own model content
    ├── backups/modules/             the modules the project uses
    └── .config/                     diagram styles and themes
```

Edit the model in Modelio, not the `.exml` files: they are Modelio's own XML format.

## License

GNU General Public License v3.0: see [LICENSE](LICENSE).

This work is part of the [MYRTUS Horizon Europe project](https://myrtus-project.eu/) (Grant No. 101135183).
