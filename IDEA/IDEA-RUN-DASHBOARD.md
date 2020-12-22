# Welcome to the super-wiki idea dashboard!


设置打开Run Dashboard （View-》Tool Windows-》Run Dashboard）

如果上述的选项里没有Run Dashboard，可以在工程目录下找.idea文件夹下的workspace.xml，在其中增加如下组件

```xml
<component name="RunDashboard">
<option name="configurationTypes">
  <set>
    <option value="SpringBootApplicationConfigurationType" />
  </set>
</option>
<option name="ruleStates">
  <list>
    <RuleState>
      <option name="name" value="ConfigurationTypeDashboardGroupingRule" />
    </RuleState>
    <RuleState>
      <option name="name" value="StatusDashboardGroupingRule" />
    </RuleState>
  </list>
</option>
<option name="contentProportion" value="0.23229814" />
</component>
```

