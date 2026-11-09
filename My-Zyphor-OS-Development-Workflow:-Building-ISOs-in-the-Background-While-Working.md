<table>
  <tr>
    <td width="100">
      <a href="https://github.com/markjasonespelita">
        <img src="https://github.com/markjasonespelita.png?size=128" width="64" height="64" alt="Mark Jason Espelita">
      </a>
    </td>
    <td>
      <strong><a href="https://github.com/markjasonespelita">Mark Jason Espelita</a></strong><br>
      Fullstack Web Developer/Programmer<br>
      <sub>markjasonespelita@gmail.com</sub><br>
      <sub>November 09, 2026 - Monday</sub>
    </td>
  </tr>
</table>

Developing and maintaining an operating system takes time, especially when building ISO images, testing packages, fixing bugs, and maintaining repositories.

But that doesn't mean I have to stop doing my regular office work while waiting for an ISO build to finish.

I've decided to use a multi-TTY workflow on Zyphor OS.

### How it works

I'm separating my development and everyday work into different virtual terminals:

- **TTY1 (F1):** Dedicated to building Zyphor OS ISO images.
- **TTY7 (F7):** My graphical desktop for browser activities, office tasks, programming, and other daily work.
- **Other TTYs:** Available for debugging, system monitoring, and maintenance.

This allows the ISO build process to continue running while I switch to my graphical desktop and work on other things.

### Does it affect system performance?

Yes. Although TTY sessions are separated, they still share the same hardware resources, including CPU, RAM, storage, and network bandwidth.

To minimize performance interference, I can lower the priority of the ISO build process using Linux utilities such as `nice` and `ionice`.

For example:

```bash
nice -n 15 ionice -c 2 -n 7 ./build-zyphor.sh
```

I can also use `htop` to monitor system resource consumption.

### Why this workflow?

Time efficiency.

Instead of waiting for an ISO build to finish before doing anything else, I can continue working on my regular programming and office responsibilities.

It's a simple but practical Linux workflow that helps me balance operating system development with everyday work.

**One machine, multiple workflows, and less wasted time.**

— Mark Jason Espelita  
Lead OS Maintainer, Zyphor OS