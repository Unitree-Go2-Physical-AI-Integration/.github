# Go2 Physical AI Integration

Software that lets a **Unitree Go2 EDU** quadruped map an office, navigate it with ROS 2 Nav2, and act on spoken requests through LLM agents. It was built on the real robot during a Robotics Engineering internship at **WSO2 (now Choreo Labs)**, Colombo, 2025–26.

<table>
<tr>
<td width="50%"><img src="media/voice_nav_demo.gif" alt="Go2 planning a path in RViz, then walking to the spoken destination"></td>
<td width="50%"><img src="media/slam_full_floor_map.png" alt="Occupancy grid of a full office floor built with SLAM Toolbox and a Hesai XT-16 LiDAR"></td>
</tr>
<tr>
<td align="center"><sub>A spoken destination becomes a Nav2 goal, then the robot walks there</sub></td>
<td align="center"><sub>Full-floor map from the real robot (Hesai XT-16 + SLAM Toolbox)</sub></td>
</tr>
</table>

## How the pieces fit

```mermaid
flowchart LR
    subgraph Base["Navigation base"]
        SLAM["go2-slam-nav2<br/>XT-16 → 2D scan → SLAM Toolbox<br/>AMCL + Nav2 on the robot"]
        SIM["go2-gazebo-slam<br/>Gazebo + CHAMP simulation"]
    end
    subgraph Agents["Agent layer"]
        VOICE["go2-voice-nav<br/>speech → destination → /goal_pose"]
        VISIT["go2-visitor-assistant<br/>face recognition + escort"]
        REACT["go2-react-controller<br/>ReAct agent, 9 robot tools"]
    end
    SCRATCH["go2-scratch-bridge<br/>block-based teleop"]
    SIM -. "configs validated first" .-> SLAM
    VOICE -- "rosbridge" --> SLAM
    VISIT -- "rosbridge" --> SLAM
    REACT -- "Unitree SDK2" --> GO2(("Go2 EDU"))
    SLAM --> GO2
    SCRATCH -- "/cmd_vel" --> GO2
```

## Repositories

| Repository | What it does | Stack |
|---|---|---|
| [**go2-slam-nav2**](https://github.com/Unitree-Go2-Physical-AI-Integration/go2-slam-nav2) | Mapping, localization and autonomous navigation on the real robot | ROS 2 Foxy, SLAM Toolbox, AMCL, Nav2, Hesai XT-16, Cyclone DDS |
| [**go2-voice-nav**](https://github.com/Unitree-Go2-Physical-AI-Integration/go2-voice-nav) | Say a place and the robot goes there. Ambiguous names get a clarifying question, and the result is spoken on the robot | OpenAI Realtime, rosbridge, Nav2 action status |
| [**go2-visitor-assistant**](https://github.com/Unitree-Go2-Physical-AI-Integration/go2-visitor-assistant) | Recognises a visitor, confirms the host, escorts them, and checks they are still following | InsightFace, YOLOv8, RAI / LangChain, Nav2 |
| [**go2-react-controller**](https://github.com/Unitree-Go2-Physical-AI-Integration/go2-react-controller) | Voice agent that moves, poses and looks around using 9 tools, including active visual search | RAI ReAct, Unitree SDK2, RealSense, OpenTelemetry tracing |
| [**go2-gazebo-slam**](https://github.com/Unitree-Go2-Physical-AI-Integration/go2-gazebo-slam) | Simulation used to tune frames and SLAM before touching hardware | ROS 2 Humble, Gazebo, CHAMP |
| [**go2-scratch-bridge**](https://github.com/Unitree-Go2-Physical-AI-Integration/go2-scratch-bridge) | Drive the robot from Scratch-style blocks, for outreach demos | TurboWarp, WebSocket, ROS 2 |

## Write-ups and demos

- [From Simulation to Reality: SLAM-Based Mapping with the Unitree Go2 EDU](https://medium.com/@sahaseashangalle/from-simulation-to-reality-slam-based-mapping-with-the-unitree-go2-edu-3d77af8b30df)
- [From Mapping to Movement: Nav2 Navigation and AI-Agent Control on the Unitree Go2 EDU](https://medium.com/@sahaseashangalle/from-mapping-to-movement-nav2-navigation-and-ai-agent-control-on-the-unitree-go2-edu-e37041259d08)
- Videos: [SLAM mapping](https://youtu.be/yUxL5dk9HRk) · [voice-driven navigation](https://youtu.be/5J1wU6w2iPk) · [mapping in simulation](https://youtu.be/83wQdtlGvSc)

## People

Built by [Sahas Eashan](https://github.com/sahas-eashan). The SLAM and Nav2 stack was built together with Jeewantha Sadaruwan.

<sub>Independent project. Not affiliated with or endorsed by Unitree Robotics.</sub>
