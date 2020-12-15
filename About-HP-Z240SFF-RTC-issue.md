Everytime the HP Z240SFF reboot from OSX, bios will have error post

About RTC , time  "Real-Time Clock Power Loss (005).

I check from some webpage say it need patching DSDT 

Comment: RTC fix to stop Post Error

Find: <47017000 70000108>

Replace: <47017000 70000102>


<dict>
                <key>Comment</key>
                <string>RTC fix to stop Post Error</string>
                <key>Count</key>
                <integer>1</integer>
                <key>Enabled</key>
                <false/>
                <key>Find</key>
                <data>
                X1ExMQ==
                </data>
                <key>Limit</key>
                <integer>0</integer>
                <key>Mask</key>
                <data>
                </data>
                <key>OemTableId</key>
                <data>
                </data>
                <key>Replace</key>
                <data>
                WFExMQ==
                </data>
                <key>ReplaceMask</key>
                <data>
                </data>
                <key>Skip</key>
                <integer>0</integer>
                <key>TableLength</key>
                <integer>0</integer>
                <key>TableSignature</key>
                <data>
                </data>
            </dict>