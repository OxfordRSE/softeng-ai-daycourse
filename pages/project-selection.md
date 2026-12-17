---
routeAlias: project-selection
disabled: true
---

# One course, two projects

<span />

The software engineering practices we cover today apply across research domains. We will use one application for the practical exercises.

<ProjectPicker />

::note
Choose the project for this session by a show of hands. You can change the selection at any time using the project menu in the bottom-right corner.
::

---

# Motivating Project

<CourseProject>
  <template #sir>

<div class="grid grid-cols-3 gap-6 items-center">

  <!-- Left: animated population compartments -->
  <div class="col-span-2">
    <center>
      Susceptible Infected Recovered (SIR) Model
    </center>
    <SIRCompartments />
  </div>

  <!-- Right: equations -->
  <div class="col-span-1 text-sm">

**Daily transitions**

$$
\begin{aligned}
\Delta I_t &= \beta \frac{S_t I_t}{N}\\
\Delta R_t &= \gamma I_t
\end{aligned}
$$

**Population updates**

$$
\begin{aligned}
S_{t+1} &= S_t-\Delta I_t\\
I_{t+1} &= I_t+\Delta I_t-\Delta R_t\\
R_{t+1} &= R_t+\Delta R_t
\end{aligned}
$$

**Constraints**

::center
$N = S + I + R$<br />
::

<br />

::center
$\beta$ (Transmission rate)<br />
$\gamma$ (Recovery rate)
::

  </div>
</div>

  </template>
  <template #visualise-brillouin-zone>

<div class="grid grid-cols-3 gap-6 items-center">

  <!-- left: selectable Brillouin zones for a square lattice -->
  <div class="col-span-2">
    <BrillouinZones :zones="[
      [[[-0.5, -0.5], [0.5, -0.5], [0.5, 0.5], [-0.5, 0.5]]],
      [
        [[-0.5, -0.5], [0, -1], [0.5, -0.5]],
        [[-1, 0], [-0.5, -0.5], [-0.5, 0.5]],
        [[0.5, 0.5], [0.5, -0.5], [1, 0]],
        [[-0.5, 0.5], [0.5, 0.5], [0, 1]],
      ],
      [
        [[-0.5, -1], [0, -1], [-0.5, -0.5]],
        [[-1, -0.5], [-0.5, -0.5], [-1, 0]],
        [[0, -1], [0.5, -1], [0.5, -0.5]],
        [[1, 0], [0.5, -0.5], [1, -0.5]],
        [[-1, 0.5], [-1, 0], [-0.5, 0.5]],
        [[0.5, 0.5], [1, 0], [1, 0.5]],
        [[-0.5, 1], [-0.5, 0.5], [0, 1]],
        [[0.5, 0.5], [0.5, 1], [0, 1]],
      ],
      [
        [[-0.5, -1], [-1 / 6, -7 / 6], [0, -1]],
        [[1 / 6, -7 / 6], [0.5, -1], [0, -1]],
        [[-1, -0.5], [-5 / 6, -5 / 6], [-0.5, -1], [-0.5, -0.5]],
        [[-7 / 6, -1 / 6], [-1, -0.5], [-1, 0]],
        [[0.5, -1], [5 / 6, -5 / 6], [1, -0.5], [0.5, -0.5]],
        [[1, 0], [1, -0.5], [7 / 6, -1 / 6]],
        [[-7 / 6, 1 / 6], [-1, 0], [-1, 0.5]],
        [[-1, 0.5], [-0.5, 0.5], [-0.5, 1], [-5 / 6, 5 / 6]],
        [[1, 0.5], [1, 0], [7 / 6, 1 / 6]],
        [[0.5, 1], [0.5, 0.5], [1, 0.5], [5 / 6, 5 / 6]],
        [[-0.5, 1], [0, 1], [-1 / 6, 7 / 6]],
        [[0.5, 1], [1 / 6, 7 / 6], [0, 1]],
      ],
    ]" />
  </div>

  <!-- right: definition and scientific use -->
  <div class="col-span-1 text-sm">

Brillouin zones are regions of reciprocal space separated by **Bragg lines**.

**Reciprocal lattice**

$$
\mathbf{b}_1 = \frac{2\pi}{a}(1,0),\qquad
\mathbf{b}_2 = \frac{2\pi}{a}(0,1)
$$

$$
\mathbf{G} = h\mathbf{b}_1 + k\mathbf{b}_2,
\qquad h,k\in\mathbb{Z}
$$

**Bragg line**

With $\mathbf{q}=\mathbf{k}/b$ and $\mathbf{g}=\mathbf{G}/b$,
$b=2\pi/a$:

$$
2\mathbf{q}\cdot\mathbf{g}=\mathbf{g}\cdot\mathbf{g}
$$

  </div>
</div>

  </template>
</CourseProject>

<ProjectSelector />
