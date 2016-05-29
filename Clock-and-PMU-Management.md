# **[Moved to FreeBSD Wiki](https://wiki.freebsd.org/dev/bhnd%284%29/pmu)**

**Previous content:**

**Clock handling with CAP_PMU Hardware**

      .----------.  .----------.  .-------------.
      | RAM Core |  | CPU Core |  | PCI(e) Core |---------.
      '-----.----'  '-----.----'  '------.------'         |
            |              \              \               |
            |               \ clkreq       \ clkreq       v
            v                v              v          .......
      .--------------------------------------------.   . PCI .
      | SoC Interconnect                           |   .......
      '--------------------------------------------'
           ^ clkreq          |               ^
     .-----'----.            v clkreq        | clk(s)
     | D11 Core |    .--------------.-----------------.
     '----------'    | Clock Select | Clock Generator |
                     '--------------'-----------------'
                                             ^
                                             |
                                         .------.
                                         | XTAL |
                                         '------'
