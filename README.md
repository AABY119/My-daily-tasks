# My-daily-tasks
My daily task Android app 
      - name: Build APK
        run: |
          cd      - name: Fix debug signing
        run: |
          sed -i '/signingConfig = signingConfigs.getByName("debugConfig")/d' "$PROJECT_DIR/app/build.gradle.kts" "$PROJECT_DIR"
