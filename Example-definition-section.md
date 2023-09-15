```            <ToolValues>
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
            </ToolValues>```