```xml
        <Definition xsi:type="MyObjectBuilder_ConveyorSorterDefinition">
            <Id>
                <TypeId>ConveyorSorter</TypeId>
                <SubtypeId>TestTool</SubtypeId>
            </Id>
            <DisplayName>Test Tool</DisplayName>
            <Icon>Textures\GUI\Icons\Cubes\ConveyorSorterLarge.dds</Icon>
            <Description>Description_ConveyorSorter</Description>
            <CubeSize>Large</CubeSize>
            <GuiVisible>false</GuiVisible>
            <BlockTopology>TriangleMesh</BlockTopology>
            <Size x="1" y="1" z="3" />
            <ModelOffset x="0" y="0" z="0" />
            <Model>Models\Cubes\Large\drill.mwm</Model>
            <Components>
                <Component Subtype="InteriorPlate" Count="40" />
                <Component Subtype="Construction" Count="100" />
                <Component Subtype="SmallTube" Count="50" />
                <Component Subtype="Computer" Count="20" />
                <Component Subtype="Motor" Count="2" />
                <Component Subtype="Construction" Count="20" />
                <Component Subtype="InteriorPlate" Count="10" />
            </Components>
            <CriticalComponent Subtype="Motor" Index="0" />
            <BuildProgressModels>
                <Model BuildPercentUpperBound="0.33" File="Models\Cubes\Large\DrillConstruction_1.mwm" />
                <Model BuildPercentUpperBound="0.66" File="Models\Cubes\Large\DrillConstruction_2.mwm" />
                <Model BuildPercentUpperBound="1.00" File="Models\Cubes\Large\DrillConstruction_3.mwm" />
            </BuildProgressModels>

            <ToolValues>
                <ToolType>Multi</ToolType>
                <EffectShape>Sphere</EffectShape>
                <WorkOrder>InsideOut</WorkOrder>
                <WorkOrigin>Hit</WorkOrigin>
                <Emitter>subpart_DrillHead</Emitter>
                <Offset x="0" y="0" z="-5" />
                <HalfExtent x="0" y="0" z="0" />
                <Radius>3</Radius>
                <Length>50</Length>
                <Speed>0.25</Speed>
                <Events>
                    <Event>
                        <Trigger>Firing</Trigger>
                        <Animations>
                            <Animation>
                                <Subpart>DrillHead</Subpart>
                                <AnimationType>Rotate</AnimationType>
                                <Direction x="0" y="0" z="-1" />
                                <Speed>720</Speed>
                                <WindupTime>60</WindupTime>
                            </Animation>
                        </Animations>
                        <Sound>
                            <Name>ToolPlayDrillIdle</Name>
                        </Sound>
                    </Event>
                    <Event>
                        <Trigger>RayHit</Trigger>
                        <ParticleEffects>
                            <ParticleEffect>
                                <Name>Smoke_DrillDust</Name>
                                <Location>Hit</Location>
                                <Dummy>subpart_DrillHead</Dummy>
                                <Offset x="0" y="0" z="-4" />
                                <Loop>true</Loop>
                            </ParticleEffect>
                        </ParticleEffects>
                        <Beams>
                            <Beam>
                                <Start>subpart_DrillHead</Start>
                                <End>Hit</End>
                                <Material>WeaponLaser</Material>
                                <Width>0.3</Width>
                                <Color>
                                    <X>225</X>
                                    <Y>100</Y>
                                    <Z>0</Z>
                                    <W>800</W>
                                </Color>
                            </Beam>
                        </Beams>
                        <Sound>
                            <Name>ToolShipDrillRock</Name>
                        </Sound>
                    </Event>
                </Events>
            </ToolValues>

            <BlockPairName>TestTool</BlockPairName>
            <MirroringY>Z</MirroringY>
            <MirroringZ>Y</MirroringZ>
            <EdgeType>Light</EdgeType>
            <BuildTimeSeconds>20</BuildTimeSeconds>
            <DamageEffectName>Damage_HeavyMech_Damaged</DamageEffectName>
            <DamagedSound>ParticleHeavyMech</DamagedSound>
            <ResourceSinkGroup>Conveyors</ResourceSinkGroup>
            <PowerInput>0.00025</PowerInput>
            <InventorySize>
                <X>1</X>
                <Y>1</Y>
                <Z>1</Z>
            </InventorySize>
            <EmissiveColorPreset>Default</EmissiveColorPreset>
            <DamageEffectName>Damage_HeavyMech_Damaged</DamageEffectName>
            <DamagedSound>ParticleHeavyMech</DamagedSound>
            <DestroyEffect>BlockDestroyedExplosion_Large</DestroyEffect>
            <DestroySound>WepSmallWarheadExpl</DestroySound>
            <PCU>25</PCU>
            <IsAirTight>true</IsAirTight>
        </Definition>
```