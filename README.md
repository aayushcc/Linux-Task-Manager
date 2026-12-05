# Linux Task Manager

Further discussions to be done after briefly studying systems engineering concepts

Proposed project details:
  1. Project implementation MUST not start until each and every feature is not finalized.
  2. Components are to be broken down recursively until we reach a level of detail that can be easily visualized or analyzed for feasibility.
  3. Development should be disgro agnostic. Dependencies will be decided with that in mind too. 
  4. Any tools can be leveraged as long as it doesn't interfere directly with the goals listed here, no need to re-invent the wheel every time

Proposed system (high level):
  1. A task/processes list like htop but in a GUI. We'll either use GTK or QT.
  2. Each process can be killed from the manager by right clicking or with a button on right side of process component.
  3. Implemented in Rust.
  4. System should be secure by design, must read a book or watch lectures for this.
  5. Performance: Minimal RAM and CPU usage (one of the use case could be when the system resources are scarce)
  6. Highly error prone, unlike windows task manager that lags itself.
  7. Add visualization like btop? Add ram usage and network speed? 
	  1.  Visualization requires animation which contradicts with point 5.
  8. Sorting in every column like Windows task manager (cpu, gpu, memory)
  9. Different units of values like % or mb, ....
  10. Columns: Pid, Program, Command, GPU, GPU memory, CPU, Network, Memory, Drive, swap 
  11. Columns should be customizable, which to show in what order
  12. Also fetch information like hw monitor??? (temps and stuff)

#### UI Framework options

1. GTK-rs: Hardest/steepest learning curve, kinda conflicts with 4 from project details.
2. Slint: Moderate difficulty, need to learn slint language.
3. Iced: Need to learn the Elm architecture: state, `Message` enum, `update`, `view`. Elegant, but the API changes between versions and docs are thinner.