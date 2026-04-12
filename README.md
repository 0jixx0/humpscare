xrandr --newmode "1080p_custom" 173.00 1920 2048 2248 2576 1080 1083 1088 1120 -hsync +vsync
xrandr --addmode DP-1-4 "1080p_custom"
xrandr --output DP-1-4 --mode "1080p_custom"
cvt 1920 1080 30
