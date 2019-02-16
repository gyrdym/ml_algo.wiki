### iteration 1:
 
Precalculated gradient vector - (8, 8, 8)

Previously calculated coefficient vector - (0, 0, 0)

Learning rate (``$ \eta $``) - 2.0

c_1 = c_1_prev - eta * partial = 0 - 2 * 8 = -16
c_2 = c_2_prev - eta * partial = 0 - 2 * 8 = -16
c_3 = c_3_prev - eta * partial = 0 - 2 * 8 = -16

c = [-16, -16, -16]

### iteration 2:

gradient = [8, 8, 8]

c_1 = c_1_prev - eta * partial_1 = -16 - 2 * 8 = -32
c_2 = c_2_prev - eta * partial_2 = -16 - 2 * 8 = -32
c_3 = c_3_prev - eta * partial_3 = -16 - 2 * 8 = -32

c = [-32, -32, -32]

iteration 3:
gradient = [8, 8, 8]

c_1 = c_1_prev - eta * partial_1 = -32 - 2 * 8 = -48
c_2 = c_2_prev - eta * partial_2 = -32 - 2 * 8 = -48
c_3 = c_3_prev - eta * partial_3 = -32 - 2 * 8 = -48

c = [-48, -48, -48]