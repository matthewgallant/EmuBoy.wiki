# Welcome to the EmuBoy wiki!
## Op Code decoding
This is a clone of the tables located [here](https://gb-archive.github.io/salvage/decoding_gbz80_opcodes/Decoding%20Gamboy%20Z80%20Opcodes.html) in the event the website goes down.
<table style="width: 100%;"><tbody><tr>
            <td style="width: 20%;"></td>
            <td>
                <table class="DissTable8">
                    <tbody><tr><th class="TableName" colspan="9">Table "r"</th></tr>
                    <tr><th class="TableDesc" colspan="9">8-bit registers</th></tr>
                    <tr><td class="Left">Index</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td></tr>
                    <tr><td class="Left">Value</td><td>B</td><td>C</td><td>D</td><td>E</td><td>H</td><td>L</td><td>(HL)</td><td>A</td></tr>
                </tbody></table>
                <table style="width: 100%;"><tbody><tr>
                    <td style="width: 47%;">
                        <table class="DissTable4">
                            <tbody><tr><th class="TableName" colspan="9">Table "rp"</th></tr>
                            <tr><th class="TableDesc" colspan="9">Register pairs featuring SP</th></tr>
                            <tr><td class="Left">Index</td><td>0</td><td>1</td><td>2</td><td>3</td></tr>
                            <tr><td class="Left">Value</td><td>BC</td><td>DE</td><td>HL</td><td>SP</td></tr>
                        </tbody></table>
                    </td>
                    <td style="width: 6%;"></td>
                    <td style="width: 47%;">
                        <table class="DissTable4">
                            <tbody><tr><th class="TableName" colspan="9">Table "rp2"</th></tr>
                            <tr><th class="TableDesc" colspan="9">Register pairs featuring AF</th></tr>
                            <tr><td class="Left">Index</td><td>0</td><td>1</td><td>2</td><td>3</td></tr>
                            <tr><td class="Left">Value</td><td>BC</td><td>DE</td><td>HL</td><td>AF</td></tr>
                        </tbody></table>
                    </td>
                </tr></tbody></table>
                <table class="DissTable8">
                    <tbody><tr><th class="TableName" colspan="5">Table "cc"</th></tr>
                    <tr><th class="TableDesc" colspan="5">Conditions</th></tr>
                    <tr><td class="Left">Index</td><td>0</td><td>1</td><td>2</td><td>3</td></tr>
                    <tr><td class="Left">Value</td><td>NZ</td><td>Z</td><td>NC</td><td>C</td></tr>
                </tbody></table>
                <table class="DissTable8">
                    <tbody><tr><th class="TableName" colspan="9">Table "alu"</th></tr>
                    <tr><th class="TableDesc" colspan="9">Arithmetic/logic operations</th></tr>
                    <tr><td class="Left">Index</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td></tr>
                    <tr><td class="Left">Value</td><td>ADD A,</td><td>ADC A,</td><td>SUB</td><td>SBC A,</td><td>AND</td><td>XOR</td><td>OR</td><td>CP</td></tr>
                </tbody></table>
                <table class="DissTable8">
                    <tbody><tr><th class="TableName" colspan="9">Table "rot"</th></tr>
                    <tr><th class="TableDesc" colspan="9">Rotation/shift operations</th></tr>
                    <tr><td class="Left">Index</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td></tr>
                    <tr><td class="Left">Value</td><td>RLC</td><td>RRC</td><td>RL</td><td>RR</td><td>SLA</td><td>SRA</td><td>SWAP</td><td>SRL</td></tr>
                </tbody></table>
            </td>
            <td style="width: 20%;"></td>
        </tr></tbody></table>
<table class="InsTableZ">
            <tbody><tr><td class="XHeader" colspan="3">FOR x=0</td></tr>
            <tr>
                <td class="Z">z=0</td>
                <td class="YTable"><table class="InsTableY">
                    <tbody><tr><td class="Q"></td><td class="Y">y=0</td><td>NOP</td><td class="Y">y=2</td><td>STOP</td></tr>
                    <tr><td class="Q"></td><td class="Y">y=1</td><td>LD (<span class="arg">nn</span>), SP</td><td class="Y">y=3</td><td>JR <span class="arg">d</span></td></tr>
                    <tr><td class="Q"></td><td class="Y"></td><td></td><td class="Y">y=4..7</td><td>JR <span class="arg">cc[y-4]</span>, <span class="arg">d</span></td></tr>
                </tbody></table></td>
                <td class="Comment">Relative jumps and assorted ops</td>
            </tr>
            <tr>
                <td class="Z">z=1</td>
                <td class="YTable"><table class="InsTableY">
                    <tbody><tr><td class="Q">q=0</td><td class="P"></td><td class="Long">LD <span class="arg">rp[p]</span>, <span class="arg">nn</span></td></tr>
                    <tr><td class="Q">q=1</td><td class="P"></td><td class="Long">ADD HL, <span class="arg">rp[p]</span></td></tr>
                </tbody></table></td>
                <td class="Comment">16-bit load immediate/add</td>
            </tr>
            <tr>
                <td class="Z">z=2</td>
                <td class="YTable"><table class="InsTableY">
                    <tbody><tr><td class="Q">q=0</td><td class="P">p=0</td><td>LD (BC), A</td><td class="P">p=2</td><td>LD (HL+), A</td></tr>
                    <tr><td class="Q"></td><td class="P">p=1</td><td>LD (DE), A</td><td class="P">p=3</td><td>LD (HL-), A</td></tr>
                    <tr><td class="Q">q=1</td><td class="P">p=0</td><td>LD A, (BC)</td><td class="P">p=2</td><td>LD A, (HL+)</td></tr>
                    <tr><td class="Q"></td><td class="P">p=1</td><td>LD A, (DE)</td><td class="P">p=3</td><td>LD A, (HL-)</td></tr>
                </tbody></table></td>
                <td class="Comment">Indirect loading</td>
            </tr>
            <tr>
                <td class="Z">z=3</td>
                <td class="YTable"><table class="InsTableY">
                    <tbody><tr><td class="Q">q=0</td><td class="P"></td><td class="Long">INC <span class="arg">rp[p]</span></td></tr>
                    <tr><td class="Q">q=1</td><td class="P"></td><td class="Long">DEC <span class="arg">rp[p]</span></td></tr>
                </tbody></table></td>
                <td class="Comment">16-bit INC/DEC</td>
            </tr>
            <tr>
                <td class="Z">z=4</td>
                <td class="YTable"><table class="InsTableY">
                    <tbody><tr><td class="Q"></td><td class="Y"></td><td class="Long">INC <span class="arg">r[y]</span></td></tr>
                </tbody></table></td>
                <td class="Comment">8-bit INC</td>
            </tr>
            <tr>
                <td class="Z">z=5</td>
                <td class="YTable"><table class="InsTableY">
                    <tbody><tr><td class="Q"></td><td class="Y"></td><td class="Long">DEC <span class="arg">r[y]</span></td></tr>
                </tbody></table></td>
                <td class="Comment">8-bit DEC</td>
            </tr>
            <tr>
                <td class="Z">z=6</td>
                <td class="YTable"><table class="InsTableY">
                    <tbody><tr><td class="Q"></td><td class="Y"></td><td class="Long">LD <span class="arg">r[y]</span>, <span class="arg">n</span></td></tr>
                </tbody></table></td>
                <td class="Comment">8-bit load immediate</td>
            </tr>
            <tr>
                <td class="Z">z=7</td>
                <td class="YTable"><table class="InsTableY">
                    <tbody><tr><td class="Q"></td><td class="Y">y=0</td><td>RLCA</td><td class="Y">y=4</td><td>DAA</td></tr>
                    <tr><td class="Q"></td><td class="Y">y=1</td><td>RRCA</td><td class="Y">y=5</td><td>CPL</td></tr>
                    <tr><td class="Q"></td><td class="Y">y=2</td><td>RLA</td><td class="Y">y=6</td><td>SCF</td></tr>
                    <tr><td class="Q"></td><td class="Y">y=3</td><td>RRA</td><td class="Y">y=7</td><td>CCF</td></tr>
                </tbody></table></td>
                <td class="Comment">Assorted operations on accumulator/flags</td>
            </tr>
            <tr><td class="XHeader" colspan="3">FOR x=1</td></tr>
            <tr>
                <td class="Z"></td>
                <td class="YTable"><table class="InsTableY">
                    <tbody><tr><td class="Q"></td><td class="Y"></td><td class="Long">LD <span class="arg">r[y]</span>, <span class="arg">r[z]</span></td></tr>
                </tbody></table></td>
                <td class="Comment">8-bit loading</td>
            </tr>
            <tr>
                <td class="Z">z=6</td>
                <td class="YTable"><table class="InsTableY">
                    <tbody><tr><td class="Q"></td><td class="Y">y=6</td><td class="Long">HALT</td></tr>
                </tbody></table></td>
                <td class="Comment"><b>Exception</b> (replaces <b>LD (HL), (HL)</b>)</td>
            </tr>
            <tr><td class="XHeader" colspan="3">FOR x=2</td></tr>
            <tr>
                <td class="Z"></td>
                <td class="YTable"><table class="InsTableY">
                    <tbody><tr><td class="Q"></td><td class="Y"></td><td class="Long"><span class="arg">alu[y]</span> <span class="arg">r[z]</span></td></tr>
                </tbody></table></td>
                <td class="Comment">Operate on accumulator and register/memory location</td>
            </tr>
            <tr><td class="XHeader" colspan="3">FOR x=3</td></tr>
            <tr>
                <td class="Z">z=0</td>
                <td class="YTable"><table class="InsTableY">
                    <tbody><tr><td class="Q"></td><td class="Y">y=0..3</td><td>RET <span class="arg">cc[y]</span></td></tr>
     <tr><td class="Q"></td><td class="Y">y=4</td><td>LD (<span class="arg">0xFF00 + n</span>), A</td>
         <td class="Y">y=6</td><td>LD A, (<span class="arg">0xFF00 + n</span>)</td></tr>
     <tr><td class="Q"></td><td class="Y">y=5</td><td>ADD SP, <span class="arg">d</span></td><td class="Y">y=7</td><td>LD HL, SP<span class="arg">+ d</span></td></tr>
                </tbody></table></td>
                <td class="Comment">Conditional return, mem-mapped register loads and stack operations</td>
            </tr>
            <tr>
                <td class="Z">z=1</td>
                <td class="YTable"><table class="InsTableY">
                    <tbody><tr><td class="Q">q=0</td><td class="P"></td><td class="Long" colspan="3">POP <span class="arg">rp2[p]</span></td></tr>
                    <tr><td class="Q">q=1</td><td class="P">p=0</td><td>RET</td><td class="P">p=2</td><td>JP HL</td></tr>
                    <tr><td class="Q"></td><td class="P">p=1</td><td>RETI</td><td class="P">p=3</td><td>LD SP, HL</td></tr>
                </tbody></table></td>
                <td class="Comment">POP &amp; various ops</td>
            </tr>
            <tr>
                <td class="Z">z=2</td>
                <td class="YTable"><table class="InsTableY">
                    <tbody><tr><td class="Q"></td><td class="Y">y=0..3</td><td>JP <span class="arg">cc[y]</span>, <span class="arg">nn</span></td></tr>
     <tr><td class="Q"></td><td class="Y">y=4</td><td>LD (<span class="arg">0xFF00+C</span>), A</td><td class="Y">y=6</td><td>LD A, (<span class="arg">0xFF00+C</span>)</td></tr>
     <tr><td class="Q"></td><td class="Y">y=5</td><td>LD (<span class="arg">nn</span>), A</td><td class="Y">y=7</td><td>LD A, (<span class="arg">nn</span>)</td></tr>
                </tbody></table></td>
                <td class="Comment">Conditional jump</td>
            </tr>
            <tr>
                <td class="Z">z=3</td>
                <td class="YTable"><table class="InsTableY">
                    <tbody><tr><td class="Q"></td><td class="Y">y=0</td><td>JP <span class="arg">nn</span></td><td class="Y">y=4</td><td><span class="arg">(removed)</span></td></tr>
                    <tr><td class="Q"></td><td class="Y">y=1</td><td><span class="arg">(CB prefix)</span></td><td class="Y">y=5</td><td><span class="arg">(removed)</span></td></tr>
                    <tr><td class="Q"></td><td class="Y">y=2</td><td><span class="arg">(removed)</span></td><td class="Y">y=6</td><td>DI</td></tr>
                    <tr><td class="Q"></td><td class="Y">y=3</td><td><span class="arg">(removed)</span></td><td class="Y">y=7</td><td>EI</td></tr>
                </tbody></table></td>
                <td class="Comment">Assorted operations</td>
            </tr>
            <tr>
                <td class="Z">z=4</td>
                <td class="YTable"><table class="InsTableY">
                    <tbody><tr><td class="Q"></td><td class="Y">y=0..3</td><td>CALL <span class="arg">cc[y]</span>, <span class="arg">nn</span></td><td class="Y">y=4..7</td><td><span class="arg">(removed)</span></td></tr>
                </tbody></table></td>
                <td class="Comment">Conditional call</td>
            </tr>
            <tr>
                <td class="Z">z=5</td>
                <td class="YTable"><table class="InsTableY">
                    <tbody><tr><td class="Q">q=0</td><td class="P"></td><td class="Long" colspan="3">PUSH <span class="arg">rp2[p]</span></td></tr>
                    <tr><td class="Q">q=1</td><td class="P">p=0</td><td>CALL <span class="arg">nn</span></td><td class="P">p=1..3</td><td><span class="arg">(removed)</span></td></tr>
                </tbody></table></td>
                <td class="Comment">PUSH &amp; various ops</td>
            </tr>
            <tr>
                <td class="Z">z=6</td>
                <td class="YTable"><table class="InsTableY">
                    <tbody><tr><td class="Q"></td><td class="Y"></td><td class="Long"><span class="arg">alu[y]</span> <span class="arg">n</span></td></tr>
                </tbody></table></td>
                <td class="Comment">Operate on accumulator and immediate operand</td>
            </tr>
            <tr>
                <td class="Z">z=7</td>
                <td class="YTable"><table class="InsTableY">
                    <tbody><tr><td class="Q"></td><td class="Y"></td><td class="Long">RST <span class="arg">y*8</span></td></tr>
                </tbody></table></td>
                <td class="Comment">Restart</td>
            </tr>
            <tr><td class="XHeader" colspan="3">&nbsp;</td></tr>
        </tbody></table>

